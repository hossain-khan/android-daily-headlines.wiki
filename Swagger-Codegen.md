Swagger codegen is a CLI tool that generates client library code for different languages.

I prefer to use local snapshot build with latest code which has more fixes. My local builds can be found at https://drive.google.com/open?id=0BxzF0o6TB4HgRGFPb2dvSF9uOEE

## NY Times
Codegen for NYTimes - http://developer.nytimes.com/

### OpenAPI Spec 
 * Top Stories V2 - https://developer.nytimes.com/top_stories_v2.json/swagger.json

####Java Retrofit Based
```
java -jar swagger-codegen-cli-v2.3.0-local-snapshot-20160919.jar generate --input-spec swagger-ny-times-top-stories.json --lang java --library retrofit2 --output nytimes-client
```

####Java Retrofit2 with RxJava
```
java -jar swagger-codegen-cli-v2.3.0-local-snapshot-20160919.jar generate --input-spec swagger-ny-times-top-stories.json --lang java --library retrofit2 -DuseRxJava=true --output nytimes-client-rxjava
```