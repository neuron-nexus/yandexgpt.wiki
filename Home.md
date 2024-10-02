# Yandex GPT Go framework

**Neuron nexus YandexGPT** is the public [Go](https://go.dev/wiki/) framework for [Yandex GPT API](https://yandex.cloud/ru/docs/foundation-models/text-generation/api-ref/), which is part of [Yandex Foundation Models](https://yandex.cloud/ru/docs/foundation-models/). Version 0.1.0 allows you to send requests to the [synchronous Yandex GPT model](https://yandex.cloud/ru/docs/foundation-models/text-generation/api-ref/TextGeneration/) and receive responses if you have an [API key or Bearer key](https://yandex.cloud/ru/docs/foundation-models/api-ref/authentication).

## Usage example

### Single Message Mode

This mode is for sending a system pompt and a single message. It is NOT intended to create a dialog with Yandex GPT.

```go
package main

import (
	"fmt"
	"github.com/neuron-nexus/yandexgpt/pkg/models/gpt"
	"github.com/neuron-nexus/yandexgpt/pkg/models/key"
	single "github.com/neuron-nexus/yandexgpt/pkg/sync/yandexGPTSyncApp/message"
)

const (
	GPT_API_KEY = "AQVN***************"
	STORAGE_ID  = "b1*****************"
)

func main() {

    // Initializing the single-mode model
	singleMode := single.New(GPT_API_KEY, key.API_KEY, STORAGE_ID)
	singleMode.SetModel(gpt.PRO) // Also posible gpt.LITE
	singleMode.SetTemperature(0.5) // Any float64 nubmer from 0 to 1
	singleMode.SetSystemPrompt("You are a professional Go programmer") // Any system prompt
    // Request from user
	singleMode.SetSingleMessage("Write a program in Go that outputs \"Hello World\" to the console") 

	resp, _ := singleMode.SendRequest()

	fmt.Println("\nAssistant:\n", resp.Result.Alternatives[0].Message.Text)
}
```

Result:
```go
package main

import "fmt"

func main() {
    fmt.Println("Hello World")
}
```
### Dialog Mode
A simple example of creating a dialog with Yandex GPT. It will allow you to communicate with the model inside the console.
```go
package main

import (
	"bufio"
	"fmt"
	"github.com/neuron-nexus/yandexgpt/pkg/models/gpt"
	"github.com/neuron-nexus/yandexgpt/pkg/models/key"
	"github.com/neuron-nexus/yandexgpt/pkg/models/role"
	"github.com/neuron-nexus/yandexgpt/pkg/sync/yandexGPTSyncApp/dialog"
	"os"
	"strings"
)

const (
	GPT_API_KEY = "AQVN***************"
	STORAGE_ID  = "b1*****************"
)

func main() {
	dialogMode := dialog.New(GPT_API_KEY, key.API_KEY, STORAGE_ID)
	dialogMode.SetModel(gpt.PRO)
	dialogMode.SetTemperature(0.5)
	dialogMode.SetSystemPrompt("You are a professional Go programmer")

	for {
		fmt.Print("You: ")
		message, _ := bufio.NewReader(os.Stdin).ReadString('\n')
		_ = dialogMode.AddMessage(role.User, strings.TrimSpace(message))
		resp, _ := dialogMode.SendRequest()
		fmt.Println("Assistant: ", resp.Result.Alternatives[0].Message.Text)
	}
}
```

## Versions

### v1.0.0 (same is v0.1.0)

Version 0.1.0 gives users the ability to use two models:
- one message and one reply mode
- dialog mode

### v2.0.0

Version 2.0.0 reworked the structure of files inside the package, fixed some bugs and changed the structure of instance customization.

Also:
- Default temperature is set to 0.3
- Default maximum response length is set to 2000 tokens
- Model selection moved to instance initialization
- Removed “dialog mode”. Now the library does NOT automatically save the response from Yandex GPT to the message structure. This must be done independently

Translated with DeepL.com (free version)