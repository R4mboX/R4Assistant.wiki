PicoVoice offers leightweight Wakeword and Speech Recognition.
You can finetune the model files on their website before downloading. 
There are 2 benefits for our Raspberry Voice Assistant Scenario: 

1. Wakeword Detection gets very efficient.
2. You can improve Smart-Home Related Command-Detection. That's important, since every Command that is not Smart-Home related get's sent to the AI-Script.

Register for an free account at:<br>
[https://picovoice.ai/](https://picovoice.ai/)<br>

Get your API-Key from the Website and enter it at Libraries/SpeechRecognizer/SR_PicoVoice.py<br>

Next head over to the console:<br>
[https://console.picovoice.ai/](https://console.picovoice.ai/)<br>

On the Top-Left Side of the Screen at "How do I build?" you can fine-tune your models. <br>
For english language all you need is the Porcupine Wakeword Model. <br>
Click on "Porcupine Wake Word" or [on this link.](Porcupine Wake Word ) <br>

Enter your WakeWord. Normally that should be your Assistant's Name. With Standard-Settings that would be "Astra". <br>
Continue until you can download the Model-File. Rename it to "Porcupine.ppn" and place it at "Libraries/SpeechRecognizer/Models" <br>

That's it, PicoVoice is ready. <br>

## Other Languages
For other languages, you also need a Porcupine Parameter File from here: <br>
[https://github.com/Picovoice/porcupine/tree/master/lib/common](https://github.com/Picovoice/porcupine/tree/master/lib/common) <br>
Rename it to Porcupine.pv <br>

You also need a Leopard Model from here: <br>
[https://github.com/Picovoice/leopard/tree/master/lib/common](https://github.com/Picovoice/leopard/tree/master/lib/common) <br>
Rename it to Leopard.pv <br>
Place both Files at the Models Folder. 

Now look at SR_PicoVoice.py again. 
Scroll down and inspect the Init() Function. You have to include those 2 uncommented lines.
That's it.