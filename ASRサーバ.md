### 数字の音声認識API

`1~9`までの発話どれかを識別します。

#### URI

/predict/number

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
  text: String,
}
```

- `status` : `OK` or `NG`
- `message` : `success` or `error message`
- `text` : `1~9`

#### curl example

```sh
$ curl -L -X POST -F "wavfile=@filename.wav" https://hack.abelab.dev/predict/number
```

### 任意テキストの音声認識API

いわゆる普通の音声認識です。

#### URI

/predict/text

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
  text: String,
}
```

- `status` : `OK` or `NG`
- `message` : `success` or `error message`
- `text` : 推論されたテキスト

#### curl example

```sh
$ curl -L -X POST -F "wavfile=@filename.wav" https://hack.abelab.dev/predict/text
```