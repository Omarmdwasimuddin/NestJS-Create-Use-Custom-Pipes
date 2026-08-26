# NestJS Pipes 

## Pipe কী?

Pipe হলো `@Injectable()` decorator দিয়ে annotate করা একটা class, যেটা `PipeTransform` interface implement করে।

Pipe-এর সাধারণত দুইটা use case থাকে:

1. **Transformation** — input data-কে চাওয়া মতো form-এ পরিবর্তন করা (যেমন: string থেকে integer বানানো)
2. **Validation** — input data check করা, valid হলে unchanged পাস করে দেওয়া, না হলে exception throw করা

দুই ক্ষেত্রেই Pipe কাজ করে controller route handler-এ যাওয়া argument-গুলোর উপর। কোনো method call হওয়ার ঠিক আগে Nest একটা Pipe বসিয়ে দেয় — Pipe সেই argument গুলো পায়, transform/validate করে, এরপরই route handler সেই (হয়তো পরিবর্তিত) argument নিয়ে call হয়।

> **Hint:** Pipe "exceptions zone"-এর ভিতরে চলে। মানে Pipe-এ যদি কোনো exception throw হয়, সেটা exceptions layer handle করে (global exception filter + current context-এ apply করা যেকোনো exception filter)। তাই Pipe-এ exception throw হলে, controller method আর execute হয় না। **এটাই বাইরে থেকে আসা data validate করার best-practice জায়গা — system-এর boundary-তেই।**

---

## Built-in Pipes

Nest-এ কিছু ready-made pipe আছে (`@nestjs/common` থেকে export হয়):

- `ValidationPipe`
- `ParseIntPipe`
- `ParseFloatPipe`
- `ParseBoolPipe`
- `ParseArrayPipe`
- `ParseUUIDPipe`
- `ParseEnumPipe`
- `DefaultValuePipe`
- `ParseFilePipe`
- `ParseDatePipe`

### `ParseIntPipe`-এর উদাহরণ

এটা transformation-এর একটা উদাহরণ — method handler-এর parameter-কে JavaScript integer-এ convert করে দেয় (convert করতে না পারলে exception throw করে)।

---

## Pipe Bind করা

`ParseIntPipe`-কে একটা route handler method-এর সাথে bind করা যাক, যাতে method call হওয়ার আগেই এটা চলে (একে বলে **method parameter level-এ binding**):

```ts
@Get(':id')
async findOne(@Param('id', ParseIntPipe) id: number) {
  return this.catsService.findOne(id);
}
```

এতে নিশ্চিত হয় — হয় `findOne()`-এ পাওয়া parameter সত্যিই একটা number হবে, না হলে route handler call হওয়ার আগেই exception throw হবে।

যেমন request যদি এভাবে আসে:

```
GET localhost:3000/abc
```

তাহলে Nest এমন exception দেবে:

```json
{
  "statusCode": 400,
  "message": "Validation failed (numeric string is expected)",
  "error": "Bad Request"
}
```

এই exception-এর কারণে `findOne()`-এর body একেবারেই execute হবে না।

উপরের উদাহরণে instance না দিয়ে class (`ParseIntPipe`) পাঠানো হয়েছে — instantiation-এর দায়িত্ব framework-এর, তাই DI-ও কাজ করে। চাইলে option customize করতে সরাসরি instance-ও দেওয়া যায়:

```ts
@Get(':id')
async findOne(
  @Param('id', new ParseIntPipe({ errorHttpStatusCode: HttpStatus.NOT_ACCEPTABLE }))
  id: number,
) {
  return this.catsService.findOne(id);
}
```

### Query parameter-এও একই কাজ করে

```ts
@Get()
async findOne(@Query('id', ParseIntPipe) id: number) {
  return this.catsService.findOne(id);
}
```

### `ParseUUIDPipe`-এর উদাহরণ

```ts
@Get(':uuid')
async findOne(@Param('uuid', new ParseUUIDPipe()) uuid: string) {
  return this.catsService.findOne(uuid);
}
```

> **Hint:** `ParseUUIDPipe()` by default UUID version 3, 4, বা 5 — এই তিনটাই parse করে। নির্দিষ্ট version চাইলে pipe option-এ version পাঠানো যায়।

---

## Custom Pipe বানানো

Nest built-in `ParseIntPipe`/`ValidationPipe` দিলেও, নিজে থেকে কীভাবে বানাতে হয় সেটা বোঝার জন্য একটা simple custom `ValidationPipe` বানানো যাক — শুরুতে এটা শুধু identity function-এর মতো কাজ করবে (input-ই output):

```ts
import { PipeTransform, Injectable, ArgumentMetadata } from '@nestjs/common';

@Injectable()
export class ValidationPipe implements PipeTransform {
  transform(value: any, metadata: ArgumentMetadata) {
    return value;
  }
}
```

> **Hint:** `PipeTransform<T, R>` একটা generic interface, যেটা প্রতিটা Pipe-কে implement করতে হয়। `T` হলো input value-এর type, `R` হলো `transform()` method-এর return type।

### `transform()` method-এর দুইটা parameter

- **value** — বর্তমানে process হওয়া method argument (route handler-এ পৌঁছানোর আগের অবস্থায়)
- **metadata** — সেই argument-এর metadata, যেটা `ArgumentMetadata` object:

```ts
export interface ArgumentMetadata {
  type: 'body' | 'query' | 'param' | 'custom';
  metatype?: Type<unknown>;
  data?: string;
}
```

| Property | কী বোঝায় |
|---|---|
| `type` | argument-টা `@Body()`, `@Query()`, `@Param()`, নাকি custom parameter |
| `metatype` | argument-এর metatype (যেমন `String`) — route handler-এ type declaration না থাকলে বা vanilla JS হলে এটা `undefined` |
| `data` | decorator-এ পাঠানো string, যেমন `@Body('string')` — parenthesis খালি থাকলে `undefined` |

> **Warning:** TypeScript-এর `interface` transpile হওয়ার সময় হারিয়ে যায়। তাই কোনো method parameter-এর type যদি class না হয়ে interface দিয়ে declare করা থাকে, তাহলে `metatype`-এর value হবে `Object`।

---

## Schema-based Validation

`CatsController`-এর `create()` method-এর উদাহরণ দেখা যাক, যেখানে service method চালানোর আগে post body validate করা দরকার:

```ts
@Post()
async create(@Body() createCatDto: CreateCatDto) {
  this.catsService.create(createCatDto);
}
```

`CreateCatDto`-এর তিনটা member (`name`, `age`, `breed`) validate করা দরকার। এটা route handler-এর ভিতরে করা যেত, কিন্তু তাতে Single Responsibility Principle (SRP) ভেঙে যায়।

Middleware দিয়ে validation করার কথা মনে হতে পারে, কিন্তু middleware execution context জানে না (কোন handler call হবে, তার parameter কী) — তাই generic validation middleware বানানো সম্ভব না। **এটাই ঠিক সেই জায়গা যেখানে Pipe-এর জন্য বানানো হয়েছে।**

### Zod দিয়ে Schema-based Validation

```bash
npm install --save zod
```

```ts
import { PipeTransform, ArgumentMetadata, BadRequestException } from '@nestjs/common';
import { ZodSchema } from 'zod';

export class ZodValidationPipe implements PipeTransform {
  constructor(private schema: ZodSchema) {}

  transform(value: unknown, metadata: ArgumentMetadata) {
    try {
      const parsedValue = this.schema.parse(value);
      return parsedValue;
    } catch (error) {
      throw new BadRequestException('Validation failed');
    }
  }
}
```

Validation pipe হয় value unchanged return করে, নয়তো exception throw করে।

### Validation Pipe Bind করা (Zod)

Zod schema:

```ts
import { z } from 'zod';

export const createCatSchema = z
  .object({
    name: z.string(),
    age: z.number(),
    breed: z.string(),
  })
  .required();

export type CreateCatDto = z.infer<typeof createCatSchema>;
```

`@UsePipes()` দিয়ে bind করা:

```ts
@Post()
@UsePipes(new ZodValidationPipe(createCatSchema))
async create(@Body() createCatDto: CreateCatDto) {
  this.catsService.create(createCatDto);
}
```

> **Hint:** `@UsePipes()` decorator আসে `@nestjs/common` থেকে।

`ZodValidationPipe`-কে নির্দিষ্ট parameter-এও apply করা যায়, built-in pipe-এর সাথে একসাথে:

```ts
@Put('/:id')
async update(
  @Param('id', ParseIntPipe) id: number,
  @Body(new ZodValidationPipe(createCatSchema)) body: CreateCatDto
): void {
  this.catsService.update(id, body);
}
```

> **Warning:** `zod` library ব্যবহার করতে `tsconfig.json`-এ `strictNullChecks` চালু থাকতে হবে।

---

## Class Validator দিয়ে Validation

> **Warning:** এই অংশের কৌশল TypeScript-নির্ভর — vanilla JavaScript app-এ কাজ করবে না।

`class-validator` library দিয়ে decorator-based validation করা যায়:

```bash
npm i --save class-validator class-transformer
```

`CreateCatDto`-তে decorator বসানো:

```ts
import { IsString, IsInt } from 'class-validator';

export class CreateCatDto {
  @IsString()
  name: string;

  @IsInt()
  age: number;

  @IsString()
  breed: string;
}
```

এখানে বড় সুবিধা: `CreateCatDto` class-ই এখন post body-এর জন্য একমাত্র "single source of truth" — আলাদা validation class বানানো লাগে না।

Annotation ব্যবহার করে `ValidationPipe`:

```ts
import { PipeTransform, Injectable, ArgumentMetadata, BadRequestException } from '@nestjs/common';
import { validate } from 'class-validator';
import { plainToInstance } from 'class-transformer';

@Injectable()
export class ValidationPipe implements PipeTransform<any> {
  async transform(value: any, { metatype }: ArgumentMetadata) {
    if (!metatype || !this.toValidate(metatype)) {
      return value;
    }
    const object = plainToInstance(metatype, value);
    const errors = await validate(object);
    if (errors.length > 0) {
      throw new BadRequestException('Validation failed');
    }
    return value;
  }

  private toValidate(metatype: Function): boolean {
    const types: Function[] = [String, Boolean, Number, Array, Object];
    return !types.includes(metatype);
  }
}
```

### কোড ব্যাখ্যা

- `transform()` method `async` — কারণ Nest sync ও async দুই ধরনের pipe-ই support করে (class-validator-এর কিছু validation Promise-based/async হতে পারে)
- Destructuring দিয়ে `ArgumentMetadata` থেকে শুধু `metatype` field বের করা হয়েছে
- `toValidate()` helper function — যদি argument-টা native JS type (String/Boolean/Number/Array/Object) হয়, তাহলে validation step আর চালানো হয় না (কারণ এগুলোতে validation decorator বসানো যায় না)
- `plainToInstance()` (class-transformer থেকে) দিয়ে plain JS object-কে typed object-এ রূপান্তর করা হয় — কারণ network request থেকে আসা raw object-এ কোনো type information থাকে না, কিন্তু class-validator-কে সেই DTO-তে বসানো decorator পড়তে হলে typed object দরকার
- শেষে, unchanged value return করে বা exception throw করে

> **Hint:** নিজে থেকে generic validation pipe বানানোর দরকার নেই — Nest-এর built-in `ValidationPipe`-ই এখানে দেখানো example-এর চেয়ে অনেক বেশি option offer করে। এই chapter-এ simple রাখা হয়েছে শুধু mechanism বোঝানোর জন্য।

> **Notice:** `class-transformer` লাইব্রেরিটা `class-validator`-এর একই author বানিয়েছেন, তাই দুটো একসাথে খুব ভালো কাজ করে।

### Bind করা

```ts
@Post()
async create(
  @Body(new ValidationPipe()) createCatDto: CreateCatDto,
) {
  this.catsService.create(createCatDto);
}
```

Parameter-scoped pipe তখনই কাজে লাগে যখন validation logic শুধু একটা নির্দিষ্ট parameter নিয়েই দরকার।

---

## Global-scoped Pipes

`ValidationPipe`-কে যতটা সম্ভব generic বানানো হয়েছে, তাই এটাকে global-scoped বানিয়ে পুরো application-এর সবগুলো route handler-এ apply করা যায়:

```ts
async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.useGlobalPipes(new ValidationPipe());
  await app.listen(process.env.PORT ?? 3000);
}
bootstrap();
```

> **Notice:** Hybrid app-এ `useGlobalPipes()` gateway/microservice-এ pipe setup করে না। "Standard" (non-hybrid) microservice app-এ এটা global ভাবেই mount হয়।

**সমস্যা:** এভাবে module-এর বাইরে থেকে register করা global pipe-এ DI দিয়ে dependency inject করা যায় না।

**সমাধান:** `APP_PIPE` token দিয়ে module-এর ভিতর থেকে global pipe register করা:

```ts
import { Module } from '@nestjs/common';
import { APP_PIPE } from '@nestjs/core';

@Module({
  providers: [
    {
      provide: APP_PIPE,
      useClass: ValidationPipe,
    },
  ],
})
export class AppModule {}
```

> **Hint:** এভাবে register করলে pipe যেই module-এই লেখা হোক, সেটা আসলে global-ই থাকে। যে module-এ pipe define করা আছে, সেখানেই এটা করা ভালো।

---

## Transformation Use Case

শুধু validation না, Pipe দিয়ে data transform-ও করা যায় — কারণ `transform()`-এর return value পুরোনো argument value-কে সম্পূর্ণ override করে দেয়।

উদাহরণ — client থেকে আসা string-কে integer-এ convert করা:

```ts
import { PipeTransform, Injectable, ArgumentMetadata, BadRequestException } from '@nestjs/common';

@Injectable()
export class ParseIntPipe implements PipeTransform<string, number> {
  transform(value: string, metadata: ArgumentMetadata): number {
    const val = parseInt(value, 10);
    if (isNaN(val)) {
      throw new BadRequestException('Validation failed');
    }
    return val;
  }
}
```

Bind করা:

```ts
@Get(':id')
async findOne(@Param('id', new ParseIntPipe()) id) {
  return this.catsService.findOne(id);
}
```

আরেকটা useful transformation উদাহরণ — request-এ পাঠানো id দিয়ে database থেকে সরাসরি user entity বের করা:

```ts
@Get(':id')
findOne(@Param('id', UserByIdPipe) userEntity: UserEntity) {
  return userEntity;
}
```

এই ধরনের transformation pipe input নেয় (id), output দেয় (UserEntity object) — এতে boilerplate code handler থেকে সরিয়ে একটা common, reusable pipe-এ নিয়ে আসা যায়।

---

## Default Value দেওয়া

`Parse*` pipe-গুলো আশা করে parameter-এর value defined থাকবে — `null`/`undefined` পেলে exception throw করে। Query string parameter না থাকলেও যাতে endpoint কাজ করে, তার জন্য `Parse*` pipe চালানোর আগে একটা default value inject করতে হবে — সেই কাজটাই করে `DefaultValuePipe`:

```ts
@Get()
async findAll(
  @Query('activeOnly', new DefaultValuePipe(false), ParseBoolPipe) activeOnly: boolean,
  @Query('page', new DefaultValuePipe(0), ParseIntPipe) page: number,
) {
  return this.catsService.findAll({ activeOnly, page });
}
```

---
| Scope | Parameter → Method → Controller → Global |
| Global + DI | `useGlobalPipes()`-এ DI কাজ করে না; `APP_PIPE` token দিলে DI কাজ করে |
| Default value | `DefaultValuePipe` দিয়ে missing query param-এর জন্য default বসানো |
