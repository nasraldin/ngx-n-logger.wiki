Welcome to the ngx-n-logger wiki!

# NgxNLogger

NGX N Logger is a simple logging module for angular (v6 and above). It allows "pretty print" to the console, as well as make debugging easier with more readable and full configurable fancy logs.

## Installation

Install from the command line:

```shell
npm install ngx-n-logger
```
```shell
ng add ngx-n-logger
```
```shell
from npm github
npm install @nasraldin/ngx-n-logger@0.0.2
```
Install via package.json:

```shell
"ngx-n-logger": "0.0.2"
```
```shell
"@nasraldin/ngx-n-logger": "0.0.2"
```

Once installed you need to import our main module:

```typescript
import { NgxNLoggerModule } from 'ngx-n-logger';
```

The only remaining part is to list the imported module in your application module, passing in a config to intialize the logger.

```typescript
@NgModule({
  ...,
  imports: [
    ...,
    NgxNLoggerModule,
    ]
  bootstrap: [AppComponent]
})
export class AppModule {
}
```
Also, you can modify default settings by pass your new setting via fromRoot() like:

```typescript
@NgModule({
  ...,
  imports: [
    ...,
    NgxNLoggerModule.forRoot({
      applicationName: 'NgxNLogger',
      appVersion: 'v0.0.2',
      isProduction: false,
      environment: 'string',
      logLevel: LoggerLevel.All,
      enableInterceptorLogging: true,
      showStyles: true,
      showTime: true,
      showEmoji: true,
      showLabel: true,
      disableLogs: false,
      fontSize: 13,
      labelColor: {[LoggerLevel.Debug]: 'red', [LoggerLevel.Info]: '#fff'},
      bgColor: {[LoggerLevel.Debug]: '#FF6419', [LoggerLevel.Info]: '#fff'},
      logEmoji: {[LoggerLevel.Debug]: '#1ee3cf', [LoggerLevel.Info]: '#fff'}
    }),
    ]
  bootstrap: [AppComponent]
})
export class AppModule {
}
```

## Usage

To use the Logger, you will need import it locally, then call one of the logging functions

```typescript
import { Component } from '@angular/core';
import { NgxNLoggerService } from 'ngx-n-logger';

@Component({
  selector: 'your-component',
  templateUrl: './your.component.html',
  styleUrls: ['your.component.scss'],
})
export class YourComponent {
  info = {
    auther: {
      email: 'nasr2ldin@gmail.com',
      website: 'http://nasraldin.com',
      twitter: 'https://twitter.com/_nasraldin',
    },
    git: 'https://github.com/nasraldin/ngx-n-logger',
    npm: 'https://www.npmjs.com/package/ngx-n-logger',
  };

  constructor(private logger: NgxNLoggerService) {
    logger.clear();
    logger.header('ngx-n-logger is running! - faster logging 😎');
    logger.log(this.info);
    logger.debug('log debug', this.info);
    logger.info('log info', this.info);
    logger.warn('log warn', this.info);
    logger.error('log error', this.info);
    logger.fatal('log fatal', this.info);
    logger.trace('log trace', this.info);
    logger.table('log trace', this.info);
  }
}
```

