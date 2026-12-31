## REST - RESOURCE MODELLING, HTTP VERBS, STATUS CODE

REST - stand for Representational State Tranfer API, bergantung kepada 3 perkara penting :
1. Modelling data as addressable resources
2. Manipulasi atau boleh diubahsuai dengan HTTP format (VERBS)
3. communicate atau connecting outcome melalui http codes = respon output melalui http code

MODEL -> MANIPULASI -> OUTPUT (STATUS CODE)

# RESOURCE MODELLING : 

semua dalam REST, di treat sebagai resource atau sumber, sama ada object, data entity, atau collection, yang dikenali sebagai URI - Uniform Resource Identifier

    Penggunaan URI mesti plural, not verbs. HTTP method pulak untuk action.
    contoh : GET / orders atau DELETE / orders / 42

    Susunan sub resources perlu ikut turutan.
    Collection : /users
    Specific item : /users/101
    Nested Collection: /users/101/orders
    Specific Nested item : /users/101/orders/42

    Nesting rules : limitkan path kepada 2-3 nested sahaja

    Gunakan parameter untuk filtering, sorting and pagination. specific.
    contoh : GET/orders?status=shipped&sort=-created_at&limit=20

    make sure huruf kecik dan hyphens.
    contoh: multi word = kebab-case

# HTTP VERBS (METHODS) : 

kena faham apa die verb, apa action yang di buat, safety? idempotent (satu action boleh try bnyk kali, tapi hasil satu) dan behavior.

VERB (kata kerja) : GET , POST, PUT, PATCH, DELETE
ACTION : READ, CREATE, REPLACE, PARTIAL UPDATE, DELETE
SAFETY? : YES, NOT, YES, NO, NO
IDEMPOTENT : YES, NOT, YES, NOT GUARANTEE, YES

# HTTP STATUS CODE (OUTPUT BAGI SUATU ACTION) :

2XX SUCCESS :
200 ok
201 created
202 accepted : tapi no output, kerja in progress
204 no content

3xx REDIRECTION :
301 move permenantly / 308 permanent redirect
304 not modified : gunakan caching headers ETag atau "Last-Modified" untuk bagitahu user cache version is still valid

4xx CLIENT ERROR :
400 bad request: format json syntax salah, missing field, invalid query
401 unauthoried
403 forbidden
404 not found 
405 method not allowed
409 conflict request with the current state (duplicate email or etc)
422 unprocessable content : json syntax betul, tapi semantic validation failed = pydantic schema
429 too many request : exceed rate limit (hacker)

5XX SERVER ERROR :
500 internal server error
502 bad gateway 
503 service unavailable : overload or under maintenance
504 gateway timeout







