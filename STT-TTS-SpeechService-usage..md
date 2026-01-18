# SpeechService - Quick Implementation Guide

## Get the service

```dart
import 'package:leodys/features/vocal_notes/injection_container.dart' as vocal_notes;
import 'package:leodys/features/vocal_notes/data/services/speech_service.dart';

final SpeechService speechService = vocal_notes.sl<SpeechService>();
```

## Use it

```dart
// Listen to voice → get text
speechService.speechText.listen((text) {
  setState(() => _myText = text);
});

// Start/stop microphone
speechService.toggleListening();

// Read text aloud
speechService.speak('Bonjour!');
```

## Full widget example

```dart
class _MyWidgetState extends State<MyWidget> {
  final _speechService = vocal_notes.sl<SpeechService>();
  String _text = '';
  bool _isListening = false;

  @override
  void initState() {
    super.initState();
    _speechService.speechText.listen((t) => setState(() => _text = t));
    _speechService.listening.listen((l) => setState(() => _isListening = l));
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text(_text),
        IconButton(
          icon: Icon(_isListening ? Icons.mic : Icons.mic_none),
          onPressed: _speechService.toggleListening,
        ),
      ],
    );
  }
}
```

## Available methods

| STT (voice → text) | TTS (text → voice) |
|--------------------|--------------------|
| `startListening()` | `speak(text)` |
| `stopListening()` | `stopSpeaking()` |
| `toggleListening()` | `toggleSpeaking(text)` |

## Available streams

| Stream | Type | Description |
|--------|------|-------------|
| `speechText` | `String` | Recognized text |
| `listening` | `bool` | Microphone active |
| `speaking` | `bool` | TTS playing |
