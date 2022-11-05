# Lombok
## ***Needs to be above micronaut annotations on classpath***

## ***For lombok to recognize micronaut annotations and inject into constructor***

> create lombok.config at root, insert line:
> 
>> ```propeties
>>    lombok.copyableannotations += io.micronaut.core.annotation.Nullable
>> ```