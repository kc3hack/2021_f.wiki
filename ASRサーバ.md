### 音声認識するAPI

#### URI

/predict/

#### method

POST

#### headers

```
'Content-Type':'application/json'
```

#### files

* wavfile

#### Response

```json
{
  status: String,
  message: String,
  class: String,
}
```

- status : `OK` or `NG`
- message : `success` or `error message`
- class : 推論されたテキスト（今回は`1~9`）

#### curl example

```sh
$ curl -L -X POST -F "wavfile=@filename.wav" https://hack.abelab.dev/predict/
```