```typescript
import {
    deserialize,
    ExtractionResult,
    Extractor,
    property,
} from 'typescript-object-serializer';

class ProcessEnvExtractor<T> extends Extractor<T> {

    public static fromEnv<C extends typeof ProcessEnvExtractor<any>>(name: string): C {
        return class extends ProcessEnvExtractor<unknown> {
            constructor() {
                super(name);
            }
        } as unknown as C;
    }

    public extract(): ExtractionResult<T> {
        return {
            data: this.transformBeforeExtract(
                process.env[this.key],
            ),
            path: `process.env.${this.key}`,
        };
    }

    public apply(): void {
        return;
    }

}

class ConfigNamespaceExtractor<T> extends Extractor<T> {

    public extract(): ExtractionResult<T> {
        return {
            data: {} as any,
            path: '',
        };
    }

    public apply(): void {
        return;
    }

}


// USAGE EXAMPLE
const SerializerTransformNumber = {
    onDeserialize: (value: unknown): number | undefined => value ? Number(value) : undefined,
};


class MongoDbConfig {

    @property(ProcessEnvExtractor.fromEnv('MONGODB_USERNAME'))
    public username: string;

    @property(ProcessEnvExtractor.fromEnv('MONGODB_PASSWORD'))
    public password: string;

    @property(ProcessEnvExtractor.fromEnv('MONGODB_HOST'))
    public host: string;

    @property(ProcessEnvExtractor.fromEnv('MONGODB_PORT'))
    public port: number;

    @property(ProcessEnvExtractor.fromEnv('MONGODB_DATABASE'))
    public database: string;

    @property(ProcessEnvExtractor.fromEnv('MONGODB_REPLICA_SET'))
    public replicaSet: string;

}

class KafkaConfig {

    @property(ProcessEnvExtractor.fromEnv('KAFKA_URL'))
    public url: string;

    @property(ProcessEnvExtractor.fromEnv('KAFKA_TOPIC'))
    public topic: string;

}


export class Config {

    @property(
        ProcessEnvExtractor.fromEnv('HTTP_PORT')
            .transform(SerializerTransformNumber),
    )
    public port = 3000;

    @property(ConfigNamespaceExtractor)
    public mongoDb: MongoDbConfig;

    @property(ConfigNamespaceExtractor)
    public kafka: KafkaConfig;

}

export const config = deserialize(Config, {});
```