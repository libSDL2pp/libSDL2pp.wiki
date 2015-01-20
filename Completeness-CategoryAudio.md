# Audio Device Management and Audio Playback

| ☑ | Function                       | libSDL2pp method(s) / Notes |
|:-:|--------------------------------|-----------------------------|
|   | ~~SDL_AudioInit~~              | internal function |
|   | ~~SDL_AudioQuit~~              | internal function |
| ☐ | SDL_BuildAudioCVT              | |
| ☑ | SDL_ClearQueuedAudio           | AudioDevice::ClearQueuedAudio() (since SDL-2.0.4) |
|   | ~~SDL_CloseAudio~~             | legacy |
| ☑ | SDL_CloseAudioDevice           | AudioDevice::~AudioDevice() |
| ☐ | SDL_ConvertAudio               | |
| ☑ | SDL_FreeWAV                    | Wav::~Wav() |
| ☐ | SDL_GetAudioDeviceName         | |
| ☑ | SDL_GetAudioDeviceStatus       | AudioDevice::GetStatus() |
| ☐ | SDL_GetAudioDriver             | |
|   | ~~SDL_GetAudioStatus~~         | legacy |
|   | ~~SDL_GetCurrentAudioDriver~~  | non-oo |
|   | ~~SDL_GetNumAudioDevices~~     | non-oo |
|   | ~~SDL_GetNumAudioDrivers~~     | non-oo |
| ☑ | SDL_GetQueuedAudioSize         | AudioDevice::GetQueuedAudioSize() (since SDL-2.0.4) |
| ☑ | SDL_LoadWAV                    | Wav::Wav() |
| ☑ | SDL_LoadWAV_RW                 | Wav::Wav() |
|   | ~~SDL_LockAudio~~              | legacy |
| ☑ | SDL_LockAudioDevice            | AudioDevice::Lock(), AudioDevice::LockHandle::LockHandle() |
|   | ~~SDL_MixAudio~~               | legacy |
| ☐ | SDL_MixAudioFormat             | |
|   | ~~SDL_OpenAudio~~              | legacy |
| ☑ | SDL_OpenAudioDevice            | AudioDevice::AudioDevice() |
|   | ~~SDL_PauseAudio~~             | legacy |
| ☑ | SDL_PauseAudioDevice           | AudioDevice::Pause() |
| ☑ | SDL_QueueAudio                 | AudioDevice::QueueAudio() (since SDL-2.0.4) |
|   | ~~SDL_UnlockAudio~~            | legacy |
| ☑ | SDL_UnlockAudioDevice          | AudioDevice::LockHandle::~LockHandle() |
