untuk pastikan endpoint API safe bagi penggunakan FILTERING / SORTING, kena pakai whitelist bagi nama path, dan validate bagi jenis data serta, operator validate melalui schema.

jangan masukkan input parameter direct ke query SQQL (ORDER BY ${req.query.sort}) kerana boleh expose server data untuk SQL INJECTION dan data leaking.

## FILTERING / SORTING - WHITELIST COLUMNS, VALIDATE WITH SCHEMA

1. Layer Safety Konsep (each layer ada guardrail)
- validation schema (pintu utama) : pastikan format query string valid
- Column whitelist & Mapping (pintu kedua) : make sure endpoint API ke server data. kalau takde dalam whitelist, reject request (400 Bad Request) RFC 9457

2. CONTOH KOD MELALUI NODE.JS :

# STEP A : SETUP WHITELIST & OPERATOR
asingkan nama parameter API daripada path sebenar -> server data.

// Pemetaan medan API -> Lajur DB sebenar (Elak dedah struktur DB)
const ALLOWED_SORT_FIELDS: Record<string, string> = { // ALLOWED dan tak dedah path sebenar
  createdAt: 'created_at',
  totalAmount: 'total_amount',
  status: 'order_status',
};

const ALLOWED_FILTER_FIELDS: Record<string, { column: string; type: 'string' | 'number' | 'enum' }> = { // asingkan nama parameter API

  status: { column: 'order_status', type: 'enum' },
  minAmount: { column: 'total_amount', type: 'number' },
};

// ALLOWED & HAD LIMIT kena ada jugak

# STEP B : VALIDATE INPUT DENGAN SCHEMA (ZOD)

gunakan ".strict()" atau ".enum()" sebagai strict rule, tak follow, reject request.

import { z } from 'zod';

const OrderQuerySchema = z.object({
  // 1. Validate Sorting (cth: ?sortBy=createdAt&sortOrder=desc)
  sortBy: z.enum(['createdAt', 'totalAmount', 'status']).default('createdAt'),
  sortOrder: z.enum(['asc', 'desc']).default('desc'),

  // 2. Validate Filtering
  status: z.enum(['PENDING', 'PAID', 'CANCELLED']).optional(),
  minAmount: z.coerce.number().min(0).max(1000000).optional(),
});

# STEP C : BUILD SAFETY QUERY (PARAMETERIZED + TIEBREAKER) // TYPESCRIPT + SQL

selepas melalui schema, gunakan nilai dari whitelist untuk bina sql

function buildSafeOrderQuery(rawQuery: unknown) {
  // 1. Jalankan validasi schema
  const parsed = OrderQuerySchema.safeParse(rawQuery);
  
  if (!parsed.success) {
    // Pulangkan format RFC 9457 Problem Details (400 Bad Request)
    throw new BadRequestProblemError('Parameter carian atau susunan tidak sah.', parsed.error.flatten());
  }

  const { sortBy, sortOrder, status, minAmount } = parsed.data;

  // 2. Dapatkan nama lajur sebenar daripada whitelist
  const dbSortColumn = ALLOWED_SORT_FIELDS[sortBy];
  const dbSortDirection = sortOrder === 'asc' ? 'ASC' : 'DESC';

  const conditions: string[] = [];
  const params: any[] = [];

  // 3. Bina klausa WHERE menggunakan Parameterized Query ($1, $2)
  if (status) {
    params.push(status);
    conditions.push(`${ALLOWED_FILTER_FIELDS.status.column} = $${params.length}`);
  }

  if (minAmount !== undefined) {
    params.push(minAmount);
    conditions.push(`${ALLOWED_FILTER_FIELDS.minAmount.column} >= $${params.length}`);
  }

  const whereClause = conditions.length > 0 ? `WHERE ${conditions.join(' AND ')}` : '';

  // 4. Gabungkan Stable Sort dengan Tiebreaker (id)
  const sql = `
    SELECT id, order_status, total_amount, created_at
    FROM orders
    ${whereClause}
    ORDER BY ${dbSortColumn} ${dbSortDirection}, id ${dbSortDirection}
    LIMIT 20;
  `;

  return { sql, params };
}

# BEST PRACTICE

- elakkan susun path tanpa index (unindexed columns)
- pasang filter cap
- sorok error yang tak sah dengan jelas

