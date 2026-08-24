## Create & Use Custom Pipes


### Create pipes
```bash
nest g pipe [name]
```
---


### Create pipes with folder
```bash
nest g pipe common/pipes/uppercase
```
> <img width="267" height="65" alt="image" src="https://github.com/user-attachments/assets/3fd72e56-1ca1-431d-bda0-ba6e859adc20" />

---


### `uppercase.pipe.ts`
```bash
import { ArgumentMetadata, Injectable, PipeTransform } from '@nestjs/common';

@Injectable()
export class UppercasePipe implements PipeTransform {
  transform(value: any, metadata: ArgumentMetadata) {
    if (typeof value === 'string') {
      return value.toUpperCase();
    }
    return value;
  }
}
```
---


### Create controller
```bash
nest g controller myname
```
---


### `myname.controller.ts`
```bash
import { Body, Controller, Post } from '@nestjs/common';
import { UppercasePipe } from 'src/common/pipes/uppercase/uppercase.pipe';

@Controller('myname')
export class MynameController {
    @Post('custom')
    transformName(@Body('name', new UppercasePipe()) name: string) {
        return { message: `Hello ${name}!` };
    }
}
```
---


> ## OUTPUT
>
> Note: Headers e Content-Type application/json add korte hobe
>
> <img width="902" height="334" alt="image" src="https://github.com/user-attachments/assets/ff4a674c-28a2-4ebf-b0a8-19e2c4ef6d77" />
>
> <img width="900" height="434" alt="image" src="https://github.com/user-attachments/assets/a70a43b3-6cd2-422b-8d2f-90dd15c56543" />
>
