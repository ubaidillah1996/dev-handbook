## RFC 9457

Adalah format JSON standard untuk bagi info error pasal API secara tersusun.

untuk elakkan kebocoran 'stack trace' dalam lifecycle production, perlu dibuang bahagian internal exception, file paths, dan query SQL, lepastu gantikan dengan mesej "detail" yang safe beserta "traceID" untuk rujukan log.

CONTOH :

json
HTTP/1.1 500 Internal Server Error
Content-Type: application/problem+json

{
  "type": "https://example.com",
  "title": "Internal Server Error",
  "status": 500,
  "detail": "Ralat tidak dijangka berlaku semasa memproses permintaan anda.",
  "instance": "/api/v1/orders/9821",
  "traceId": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"
}

detail : penerangan khas untuk action ni. jangan sekali2 letak raw messasge exception  atau stack trace kat sini.
instance : rujukan URI kenal pasti path endpoint
traceid : memudahkan team developement untuk cari stack trace dalam log tanpa expose kepada user.

# CONTOH :

1. ASP.NET CORE (.NET 8+)

asp.next core mempunyai build-in RFC 9457 melalui "AddProblemDetails()".

var builder = WebApplication.CreateBuilder(args);

// Mengaktifkan RFC 9457 Problem Details secara automatik
builder.Services.AddProblemDetails(options =>
{
    options.CustomizeProblemDetails = context =>
    {
        // Sertakan TraceId untuk rujukan log dalaman
        context.ProblemDetails.Extensions["traceId"] = context.HttpContext.TraceIdentifier;
        
        // Pastikan tiada butiran ralat bocor di luar persekitaran Development
        if (!builder.Environment.IsDevelopment())
        {
            context.ProblemDetails.Detail = "Ralat tidak dijangka berlaku. Sila hubungi sokongan dengan menyertakan traceId.";
        }
    };
});

var app = builder.Build();

// Menukar ralat kepada ProblemDetails tanpa stack trace
app.UseExceptionHandler(); 
app.UseStatusCodePages();

2. SPRING BOOT (JAVA/KOTLIN)

Spring Boot3+ menyokong "ProblemDetail". Pastikan "server.error.include-stacktrace" ditetapkan kepada "never" dalam file configure.

"application.yml"

server :
    error"
        include-stacktrace: never
        include-message : never
spring: 
    mvc :
        problemdetails:
            enabled: true

"RestControlleradvice"

@RestControllerAdvice
public class GlobalExceptionHandler extends ResponseEntityExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    @ExceptionHandler(Exception.class)
    public ProblemDetail handleGenericException(Exception ex, HttpServletRequest request) {
        String traceId = UUID.randomUUID().toString();
        
        // Rekod stack trace sebenar dalam log dalaman SAHAJA
        log.error("TraceId: {} - Ralat tidak dikendali di {}", traceId, request.getRequestURI(), ex);

        ProblemDetail problem = ProblemDetail.forStatusAndDetail(
            HttpStatus.INTERNAL_SERVER_ERROR,
            "Ralat tidak dijangka berlaku." // Mesej selamat, elakkan ex.getMessage()
        );
        problem.setTitle("Internal Server Error");
        problem.setType(URI.create("https://example.com"));
        problem.setInstance(URI.create(request.getRequestURI()));
        problem.setProperty("traceId", traceId);

        return problem;
    }
}


# SEMAK UNTU SAFETY

- Jangan hantar "err.message" secara direct. bagi status code 500.
- tetapkan header "content-type" yang tepat. always return "application/problem+json"
- handle error validation dengan status code "400/402".