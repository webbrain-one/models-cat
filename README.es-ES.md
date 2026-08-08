

# models-cat
models-cat es un cliente de Rust no oficial para [ModelScope](https://www.modelscope.cn/) Hub, inspirado en [hf-hub](https://github.com/huggingface/hf-hub). Nacido de una necesidad simple: "Construir una aplicación de escritorio en Rust que requiera descargas de modelos/conjuntos de datos sin que exista un cliente de Rust adecuado."

¿Cuándo usar models-cat para descargas de modelos? Tres escenarios principales:
1. Restricciones de red que impiden el acceso a [huggingface](https://huggingface.co/) a través de hf-hub.
2. Aunque hf-hub puede descargar desde [hf-mirror](https://hf-mirror.com/), no se garantiza la estabilidad ni las velocidades de descarga.
3. Alojar modelos en ModelScope Hub garantiza estabilidad y velocidad, pero hf-hub no es compatible con ModelScope; se requiere models-cat.

## Características
- Descarga y gestión de caché de modelos/conjuntos de datos, sincrónica y asíncrona
- Acceso seguro a archivos de forma concurrente
- Validación de caché local (SHA256)
- Devolución de llamada para el progreso de descarga

## Uso

Descarga sincrónica：

```rust
use models_cat::{download_model_with_progress, ProgressBarWrapper};

download_model_with_progress(
    "BAAI/bge-small-zh-v1.5",
    "model.safetensors",
    ProgressBarWrapper::default(),
).unwrap();
```

Nota: El nombre del archivo incluyendo la extensión y el directorio padre, como `model.safetensors` o `safetensors/model.safetensors`.

Descarga asíncrona：

```rust
use models_cat::asynchronous::{download_model_with_progress, ProgressBarWrapper};

download_model_with_progress(
    "BAAI/bge-small-zh-v1.5",
    "model.safetensors",
    ProgressBarWrapper::default(),
).await.unwrap();
```

La descarga asíncrona requiere habilitar la funcionalidad tokio: 

```toml
model-cat = { version = "*", features = ["tokio"] }
```

Descarga modelos desde repositorios alojados en ModelScope como [BAAI/bge-small-zh-v1.5](https://www.modelscope.cn/models/BAAI/bge-small-zh-v1.5) al almacenamiento local, la ruta de caché predeterminada es `[HOME_DIR].cache/modelscope/hub/models--BAAI--bge-small-zh-v1.5/`.

Al usar las funciones abreviadas, puedes configurar la ruta de caché local mediante la variable de entorno `MODELS_CAT_CACHE_DIR`. Alternativamente, puedes usar `ModelsCat` y pasar la ruta de caché local durante la inicialización.

[English](https://github.com/zhaoyii/models-cat) | [中文](https://github.com/zhaoyii/models-cat/blob/main/README.zh-CN.md)
