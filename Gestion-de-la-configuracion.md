# Repositorio
El proyecto se encuentra almacenado en un repositorio Github su url es: https://github.com/constanzasanmartino/green-globe.git. 

# Versionado
Las versiones se identificaran con una nomenclatura numérica con la siguiente estructura  :
> mayor.menor.revision.parche

Cada uno de estos números tienen el siguiente significado:
* mayor: es el numero de release
* menor: es una pequeña modificación sobre la funcionalidad del release
* revisiones: se modifican cuando hay revisiones de código ante fallos de la aplicación.
* parche: este dígito tiene el objetivo de llevar la cuenta del número de veces que una entrega se rechaza, por incumplimiento de algún requisitos de la gestión de entregas o del proyecto.

Las versiones del proyecto de encuentran en: https://github.com/constanzasanmartino/green-globe/releases .
Cada una de las versiones contiene dos archivos comprimidos, uno . zip y otro .tar.gz los cuales son un respaldo del estado del proyecto en ese momento. Estos son automáticamente generados por Github cuando se crea una nueva versión. Adicionalmente tiene un archivo  con extensión .apk el cual  es el empaquetado del proyecto para ser instalado y ejecutado en android.
Se genera una versión como resultado de cada sprint. En el primer sprint no se generó ninguna versión por no  tener un producto desplegado en android.
Ramas
Se trabaja solo en la rama master. Esto reduce los inconvenientes existentes cuando se unen dos ramas de desarrollo, como  son las inconsistencias y no poder generar un build.


# Integracion Continua
Como servidor de integración continua  se eligió Travis CI por su fácil integración, valga la redundancia, con Github. 
El servidor construye el proyecto angular, le efectúa  pruebas unitarias y algunas pruebas funcionales automatizadas. Luego despliega el producto de la compilación en un hosting en  firebase.
Actualmente el pipeline en Travis es:

> language: android
* > jdk: oraclejdk8
> env:
>   global:
>   - ANDROID_API_LEVEL=28
>   - ANDROID_BUILD_TOOLS_VERSION=28.0.3
>   - ANDROID_ABI=armeabi-v7a
>  
> android:
>   components:
>     - tools
>     - platform-tools
>     - tools
>     - extra-android-m2repository
>   licenses:
>     - 'android-sdk-preview-license-52d11cd2'
>     - 'android-sdk-license-.+'
>     - 'google-gdk-license-.+'
>  
>  
> before_install:
>   - touch $HOME/.android/repositories.cfg
>   - yes | sdkmanager "platforms;android-28"
>   - yes | sdkmanager "build-tools;28.0.3"
>  
> install:
>   - nvm install 12.16.2 
>   - npm install 
>   - npm install -D puppeteer
>   - npm install -g  @angular/cli
>  
> before_cache:
>   - rm -f  $HOME/.gradle/caches/modules-2/modules-2.lock
>   - rm -fr $HOME/.gradle/caches/*/plugin-resolution/
>  
> cache:
>   directories:
>   - $HOME/.gradle/caches/
>   - $HOME/.gradle/wrapper/
>   - $HOME/.android/build-cache
>  
> before_script:
>   - chmod +x  ./android/gradlew 
>      
> script:
>   - ng build --prod=false
>   - npx cap copy
>   - npx cap copy android
>   - cd android
>   - ./gradlew assembleDebug  --stacktrace
>  
> after_success:
>   - ../firebase deploy --token $FIREBASE_TOKEN
>  
> deploy:
*  >    provider: releases
*  >   api-key: $GITHUB_TOKEN
*  >   file: $TRAVIS_BUILD_DIR/android/app/build/outputs/apk/debug/app-debug.apk
*  >   skip_cleanup: true
*  >   name: dev-build-$TRAVIS_TAG
*  >   body: Automatic build of $TRAVIS_BRANCH ($TRAVIS_COMMIT) built by Travis CI on $(date +'%F %T %Z').
*  >   prerelease: true
*  >   overwrite: true
*  >   target_commitish: $TRAVIS_COMMIT
*  >   on:
**   >     tags: true
**   >     branch: master
 >  
> notifications:
>   email:
- >      rodriguezlucasjavier1984@gmail.com
- >      constanza.sanmartino@gmail.com
- >      chiesapaula9@gmail.com 

El archivo de encuentra en https://github.com/constanzasanmartino/green-globe/blob/master/.travis.yml.

