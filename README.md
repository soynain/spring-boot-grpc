# spring-boot-grpc
I think before going full IA/Infraestructure, I'm going to check deep technical topics.

Antes de pasar a terraform, o la IA, me gustaria profundizar en tópicos de micros antes de avanzar.

Hay muchos patrones que sobran por validar, entre esos están unos que involucran el pubsub como el Dead Letter y el outbox
que parece si son importantes de checar cuando se trata de un sistema SAGA pero auténtico. Y la otra
es el gRPC.

Empezaremos por gRPC, es un framework que nos permite conexiones por medio de HTTPS/2, el cual su caracteristica
es ofrecer comunicación bilateral. gRPC nos permite conectar sistemas distrubuidos por medio de streaming, esto porque también
usa TCP.

¿Qué te ofrece gRPC? compactibilidad en tus payloads, baja latencia y alto rendimiento en múltiples
peticiones. Las desventajas de este protocolo es que es más dificil de debuguear
por el formato binario, es un ecosistema jovén con comunidad nueva, y hasta la fecha
se documenta que no todos los navegadores soportan HTTP2, tendrías que aplicar proxy.

Aunque si implementaras GRPC en capas más bajas sería más benefico, dependiendo...

Ahora sí, vamos a ver como se implementa y como son esas difcultades:

Para gRPC requieres la dependencia de maven, aunque minimo ya debes tener spring boot 4.0.0>=, así
que tenlo en cuenta en tus migraciones.

<img width="1866" height="415" alt="image" src="https://github.com/user-attachments/assets/e4486bd0-02a3-405b-a747-cfcaabf1636d" />

En la documentación de spring te pedirá que en intellij idea pongas un mark sourced resources o algo así, en vscode
debes nomás modificar el .vscode de esta manera:

<img width="1658" height="562" alt="image" src="https://github.com/user-attachments/assets/827fb08d-32d5-4ef4-9f62-8781e48049c0" />

````settings.json
{
    "java.configuration.updateBuildConfiguration": "interactive",
    "java.project.sourcePaths": [
        "src/main/java",
        "target/generated-sources/protobuf/com/microb/grpcmain/proto/java",
        "target/generated-sources/protobuf/com/microb/grpcmain/proto/grpc-java"
    ]
}
````

Ahora, al nosotros generar un archetype con spring grpc, nos dará la siguiente estructura:

<img width="420" height="885" alt="image" src="https://github.com/user-attachments/assets/fd11f9f9-9506-4246-ae0a-1058aa64ed9c" />

En base a esto, nos genera los folders constants, service y proto. Nosotros debemos configurar nuestro contrato principal proto,
donde albergaran de acuerdo a múltiples lógicas nuestras pre implementaciones de request y response. Yo solo seguí el ejemplo:

````config.proto
syntax = "proto3";

option java_multiple_files = true;
option java_package = "com.microb.grpcmain.proto";
option java_outer_classname = "CrudProtoService";

// The greeting service definition.
service Simple {
  // Sends a greeting
  rpc pruebaPostGrpc(HelloRequest) returns (HelloReply) {}
  rpc streamPostGrpc(HelloRequest) returns (stream HelloReply) {}
}

// The request message containing the user's name.
message HelloRequest {
  string username = 1;
}

// The response message containing the greetings
message HelloReply {
  string message = 1;
  string age = 2;
  string status = 3;
}
````
Te generará estos archivos:

<img width="406" height="279" alt="image" src="https://github.com/user-attachments/assets/06a4db8a-d918-45c3-a22d-de17d8098eaf" />


Los implementas así, la documentación también hace incapie en los interceptores:

````main.java
@Service
public class ExampleService extends SimpleGrpc.SimpleImplBase {

    @Override
    public void pruebaPostGrpc(HelloRequest request, StreamObserver<HelloReply> responseObserver) {
        // TODO Auto-generated method stub
        System.out.println(request.getUsername());

        System.out.println(GrpcCommonHeaders.X_REQUEST_UUID.get());

        HelloReply replyTesting = HelloReply.newBuilder().setMessage("Si funciona").setAge("12").setStatus("LISTO").build();

        responseObserver.onNext(replyTesting);
        responseObserver.onCompleted();
    }

    @Override
    public void streamPostGrpc(HelloRequest request, StreamObserver<HelloReply> responseObserver) {
        // TODO Auto-generated method stub
        super.streamPostGrpc(request, responseObserver);
    }
    
}

````

Y pruebas en postman de la siguiente manera:

<img width="1971" height="1268" alt="image" src="https://github.com/user-attachments/assets/2e3172af-650c-46a9-9a50-0b93230d5339" />

<img width="1353" height="287" alt="image" src="https://github.com/user-attachments/assets/a69aa277-e0eb-4ddb-bb57-b25535182f9a" />


Correcto, como puedes ver en consola, también puedes propagar headers, que en grpc se denomina metadata, al igual que puedes obtenerlos.

````main.java
package com.microb.grpcmain.config;

import java.util.UUID;

import org.springframework.grpc.server.GlobalServerInterceptor;
import org.springframework.stereotype.Component;

import com.microb.grpcmain.Constants.GrpcCommonHeaders;

import io.grpc.Context;
import io.grpc.Contexts;
import io.grpc.Metadata;
import io.grpc.ServerCall;
import io.grpc.ServerCall.Listener;
import io.grpc.ServerCallHandler;
import io.grpc.ServerInterceptor;

@GlobalServerInterceptor
@Component
public class GetHeaders implements ServerInterceptor{

     private static final Metadata.Key<String> HEADER_KEY = 
        Metadata.Key.of("client-id", Metadata.ASCII_STRING_MARSHALLER);

    @Override
    public <ReqT, RespT> Listener<ReqT> interceptCall(ServerCall<ReqT, RespT> arg0, Metadata arg1,
            ServerCallHandler<ReqT, RespT> arg2) {
        // TODO Auto-generated method stub
            Context context = Context.current().withValue(GrpcCommonHeaders.X_REQUEST_UUID, UUID.randomUUID().toString());

            return Contexts.interceptCall(context, arg0, arg1, arg2);
        //    return arg2.startCall(arg0, arg1);
      //  throw new UnsupportedOperationException("Unimplemented method 'interceptCall'");
    }
    
}

````

IMPORTANTE: Debes usar una clase singleton para setear propiedades nuevas, así como para obtenerlas, ya que estas clases usan el tipado para
setear desde el principio que tipo de dato guarda y retorna.

GRPC también te permite crear streaming events como con webflux.


<img width="2558" height="1439" alt="image" src="https://github.com/user-attachments/assets/07ff75ab-8b83-4f3f-b7c3-3e6b551e2d2d" />


Ahora, crearemos otro ejemplo sencillito de microservicios. Como no puedes implementar grpc en algunos exploradores, debes crear un
Backend for Frontend que funcione con rest.

````config.java
@Configuration
public class ConfigProps {


    @Bean
    public ManagedChannel managedChannel() {
        return io.grpc.ManagedChannelBuilder.forAddress("0.0.0.0", 9090).usePlaintext().build();
    }

    // CREATE a CrudProtoServiceBaseGrpc.CrudProtoServiceBaseBlockingV2Stub bean method that uses the ManagedChannel to create a stub for the CrudProtoService.
    @Bean
    public SimpleGrpc.SimpleBlockingV2Stub crudProtoServiceStub() {
        // CREATE and return a new stub for the CrudProtoService using the created channel.
        return SimpleGrpc.newBlockingV2Stub(managedChannel());
    }
}


/**Y un client rapidito solo para testear*/
@Component
public class ExampleGrpcClient {
    
    @Autowired
    private SimpleGrpc.SimpleBlockingV2Stub myServiceStub;

    public String testConn(HelloRequest request){

        try {
            var response = myServiceStub.pruebaPostGrpc(request);
            System.out.println(response.getMessage());
            return "Ok";
        } catch (StatusException e) {
            // TODO Auto-generated catch block
            e.printStackTrace();
            return "Error";
        }
        
    }
}
````

De esta manera, ya logras conectarte a un ecosistema gRPC en común. Te darás cuenta que se menciona un BlockingStub.
Stub se le denomina a las estrategias de tipo de espera de respuesta de una petición. 


<img width="687" height="230" alt="image" src="https://github.com/user-attachments/assets/30008385-e635-4896-825c-7d5e09042507" />

En resumidas, puedes definir stubs para comunicación asincrona, de esa manera tu petición se canaliza a un wait loop
y no bloquea tu hilo principal, o hacerlo bloqueante. Lo que te permite es incluso combinarlo con webflux asi que te puede presentar
una ventaja incluso en migraciones.

Y cuando vinculamos microa con micro b, obtenemos el siguiente resultado ^^

Micro A:

<img width="1941" height="1047" alt="image" src="https://github.com/user-attachments/assets/f6f99060-35d0-4524-a48c-99080b1a071a" />

Hacia microB correctamente:


<img width="1779" height="312" alt="image" src="https://github.com/user-attachments/assets/940a21d5-0569-4a07-8f99-5b37a0695cd5" />

En prewarmup obtendremos al principio 900 ms, pero ya con más peticiones obtenemos 10 u 11 ms por consulta, es bastante rápido, e inmediato:


<img width="1927" height="945" alt="image" src="https://github.com/user-attachments/assets/4375469f-7040-4084-9a0a-edc3eda70d5a" />

Se nota el performance. ahora otros conceptos. Para añadir dinamismo puedes usar tu application.yml para definir pre rutas de host.

````main.java
@Bean
    public ManagedChannel managedChannel() {
        io.grpc.ManagedChannelBuilder instance = io.grpc.ManagedChannelBuilder.forAddress(globalHost, 9090);

        return negotiationType.equals("plaintext") ? instance.usePlaintext().build() : instance.useTransportSecurity().build();
       
    }
````

Y con esto defines si es por TLS o por plain text, plaintext es para desarrollo, puesto que debes implementar en producción
TLS. Otra cosa:


<img width="647" height="282" alt="image" src="https://github.com/user-attachments/assets/54305a01-04ae-431a-9012-3c37ce5f8fd4" />

Para kubernetes se deberá usar ISTIO para el hosting de estos micros, puesto que HTTP/2 mantiene conexiones largas
y puede no distrubuir cargas a todos los pods. Requerirás istio para los mesh.

Lo cual me hace ruido ahora si de por qué usaban istio en mi anterior experiencia laboral... porque a lo mejor querian migrar a futuro a grpc.
Aunque creo están bien idiotas para siquiera pensarlo jajajajaja.

De ahí en fuera hemos aplicado lo básico de GRPC, los otros conceptos son los tipos de comunicaciones que es por cliente, por server
y bidireccional, te permite de acuerdo a la docu (https://grpc.io/docs/what-is-grpc/core-concepts/) jugar al ping pong con las solicitudes,
mientras recibes n mensajes, puedes ir respondiendo n solicitudes.

La idea es crear backends multiclientes, y de alto rendimiento:


<img width="1436" height="923" alt="image" src="https://github.com/user-attachments/assets/a5d24026-d1ca-4570-af09-9e935330b13f" />


Si... yo también me lo pregunté, ¿cuál es la diferencia entre Webflux y GRPC? bueno, gRPC es un framework basado en HTTP/2, y maneja su propio protocolo, pueden hacer
lo mismo, pero gRPC tiene  mas ventaja. Webflux trabaja con json, y maneja más el concepto del asincronismo, puedes crear streams con el aún así.

Pero aunque parezca fácil mi ejemplo, debes de confiar en versiones LTS para esta clase de features, y este marco de spring no tiene mucho que se estrenó:


<img width="1596" height="1245" alt="image" src="https://github.com/user-attachments/assets/d23572ad-e162-46bc-b9ef-f4094918205e" />

Mucho ojo al elegir tu stack para adaptar grpc en spring boot, puedes considerar usar otros lenguajes y frameworks para hacer adaptaciones 
iniciales.
