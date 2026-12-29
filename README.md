Last updated: 2026-12-02

# مكتبة mido للغة APL

ملفات ورسائل MIDI. كلمات عربية للغة APL تلف حزمة Python الحقيقية `mido`.

## التثبيت

```
عمار مكتبة تحميل mido
```

أو من داخل مشروعك:

```apl
استورد mido
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `mido`، فلازم تكون متسطبة:

```
pip install mido
```

## الكلمات اللي بتضيفها

**225 عنصراً عربياً** (الدوال: 197، الثوابت: 28).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ميدو_بارسير_بارس` | `mido.parser.parse` | دالة |
| `ميدو_بارسير_بارس_كل` | `mido.parser.parse_all` | دالة |
| `ميدو_بارسير_بارسير` | `mido.parser.Parser` | دالة |
| `ميدو_بارسير_بارسير_بيندينج` | `mido.parser.Parser.pending` | دالة |
| `ميدو_بارسير_بارسير_جلب_ميساج` | `mido.parser.Parser.get_message` | دالة |
| `ميدو_بارسير_بارسير_فيد` | `mido.parser.Parser.feed` | دالة |
| `ميدو_بارسير_بارسير_فيد_بيت` | `mido.parser.Parser.feed_byte` | دالة |
| `ميدو_باكيندس_باكيند_باكيند` | `mido.backends.backend.Backend` | دالة |
| `ميدو_باكيندس_باكيند_باكيند_افتح_اوتبوت` | `mido.backends.backend.Backend.open_output` | دالة |
| `ميدو_باكيندس_باكيند_باكيند_افتح_ينبوت` | `mido.backends.backend.Backend.open_input` | دالة |
| `ميدو_باكيندس_باكيند_باكيند_افتح_يوبورت` | `mido.backends.backend.Backend.open_ioport` | دالة |
| `ميدو_باكيندس_باكيند_باكيند_جلب_اوتبوت_ناميس` | `mido.backends.backend.Backend.get_output_names` | دالة |
| `ميدو_باكيندس_باكيند_باكيند_جلب_ينبوت_ناميس` | `mido.backends.backend.Backend.get_input_names` | دالة |
| `ميدو_باكيندس_باكيند_باكيند_جلب_يوبورت_ناميس` | `mido.backends.backend.Backend.get_ioport_names` | دالة |
| `ميدو_باكيندس_باكيند_باكيند_حمّل` | `mido.backends.backend.Backend.load` | دالة |
| `ميدو_باكيندس_رتميدي_وتيلس_يكسباند_السا_بورت_اسم` | `mido.backends.rtmidi_utils.expand_alsa_port_name` | دالة |
| `ميدو_بورتس_IO_بورت` | `mido.ports.IOPort` | دالة |
| `ميدو_بورتس_أساس_IO_بورت` | `mido.ports.BaseIOPort` | دالة |
| `ميدو_بورتس_أساس_اوتبوت` | `mido.ports.BaseOutput` | دالة |
| `ميدو_بورتس_أساس_اوتبوت_بانيك` | `mido.ports.BaseOutput.panic` | دالة |
| `ميدو_بورتس_أساس_اوتبوت_ريسيت` | `mido.ports.BaseOutput.reset` | دالة |
| `ميدو_بورتس_أساس_اوتبوت_سيند` | `mido.ports.BaseOutput.send` | دالة |
| `ميدو_بورتس_أساس_بورت` | `mido.ports.BasePort` | دالة |
| `ميدو_بورتس_أساس_بورت_أغلق` | `mido.ports.BasePort.close` | دالة |
| `ميدو_بورتس_أساس_ينبوت` | `mido.ports.BaseInput` | دالة |
| `ميدو_بورتس_أساس_ينبوت_بول` | `mido.ports.BaseInput.poll` | دالة |
| `ميدو_بورتس_أساس_ينبوت_تكرار_بيندينج` | `mido.ports.BaseInput.iter_pending` | دالة |
| `ميدو_بورتس_أساس_ينبوت_ريسيف` | `mido.ports.BaseInput.receive` | دالة |
| `ميدو_بورتس_بانيك_ميساجيس` | `mido.ports.panic_messages` | دالة |
| `ميدو_بورتس_جلب_نوم_وقت` | `mido.ports.get_sleep_time` | دالة |
| `ميدو_بورتس_دومي_قفل` | `mido.ports.DummyLock` | دالة |
| `ميدو_بورتس_ريسيت_ميساجيس` | `mido.ports.reset_messages` | دالة |
| `ميدو_بورتس_ضبط_نوم_وقت` | `mido.ports.set_sleep_time` | دالة |
| `ميدو_بورتس_مولتي_بورت` | `mido.ports.MultiPort` | دالة |
| `ميدو_بورتس_مولتي_تكرار_بيندينج` | `mido.ports.multi_iter_pending` | دالة |
| `ميدو_بورتس_مولتي_ريسيف` | `mido.ports.multi_receive` | دالة |
| `ميدو_بورتس_مولتي_سيند` | `mido.ports.multi_send` | دالة |
| `ميدو_بورتس_نوم` | `mido.ports.sleep` | دالة |
| `ميدو_بورتس_يتشو_بورت` | `mido.ports.EchoPort` | دالة |
| `ميدو_توكينيزير_توكينيزير` | `mido.tokenizer.Tokenizer` | دالة |
| `ميدو_توكينيزير_توكينيزير_فيد` | `mido.tokenizer.Tokenizer.feed` | دالة |
| `ميدو_توكينيزير_توكينيزير_فيد_بيت` | `mido.tokenizer.Tokenizer.feed_byte` | دالة |
| `ميدو_سكريبتس_ميدو_بلي_بارس_ارجس` | `mido.scripts.mido_play.parse_args` | دالة |
| `ميدو_سكريبتس_ميدو_بلي_بلي_ملف` | `mido.scripts.mido_play.play_file` | دالة |
| `ميدو_سكريبتس_ميدو_بلي_مين` | `mido.scripts.mido_play.main` | دالة |
| `ميدو_سكريبتس_ميدو_بورتس_برينت_بورتس` | `mido.scripts.mido_ports.print_ports` | دالة |
| `ميدو_سكريبتس_ميدو_بورتس_مين` | `mido.scripts.mido_ports.main` | دالة |
| `ميدو_سكريبتس_ميدو_سيرف_بارس_ارجس` | `mido.scripts.mido_serve.parse_args` | دالة |
| `ميدو_سكريبتس_ميدو_سيرف_مين` | `mido.scripts.mido_serve.main` | دالة |
| `ميدو_سكريبتس_ميدو_كونيكت_بارس_ارجس` | `mido.scripts.mido_connect.parse_args` | دالة |
| `ميدو_سكريبتس_ميدو_كونيكت_مين` | `mido.scripts.mido_connect.main` | دالة |
| `ميدو_سوكيتس_بارس_ادريس` | `mido.sockets.parse_address` | دالة |
| `ميدو_سوكيتس_بورت_سيرفير` | `mido.sockets.PortServer` | دالة |
| `ميدو_سوكيتس_بورت_سيرفير_اكسيبت` | `mido.sockets.PortServer.accept` | دالة |
| `ميدو_سوكيتس_سوكيت_بورت` | `mido.sockets.SocketPort` | دالة |
| `ميدو_سوكيتس_فورمات_ادريس` | `mido.sockets.format_address` | دالة |
| `ميدو_سوكيتس_كونيكت` | `mido.sockets.connect` | دالة |
| `ميدو_سيكس_اقرأ_سيكس_ملف` | `mido.syx.read_syx_file` | دالة |
| `ميدو_سيكس_اكتب_سيكس_ملف` | `mido.syx.write_syx_file` | دالة |
| `ميدو_ضبط_باكيند` | `mido.set_backend` | دالة |
| `ميدو_فروزين_ثاو_ميساج` | `mido.frozen.thaw_message` | دالة |
| `ميدو_فروزين_فروزين` | `mido.frozen.Frozen` | دالة |
| `ميدو_فروزين_فروزين_ميتا_ميساج` | `mido.frozen.FrozenMetaMessage` | دالة |
| `ميدو_فروزين_فروزين_ميساج` | `mido.frozen.FrozenMessage` | دالة |
| `ميدو_فروزين_فروزين_ونكنون_ميتا_ميساج` | `mido.frozen.FrozenUnknownMetaMessage` | دالة |
| `ميدو_فروزين_فريز_ميساج` | `mido.frozen.freeze_message` | دالة |
| `ميدو_فروزين_يس_فروزين` | `mido.frozen.is_frozen` | دالة |
| `ميدو_ميديفيليس_تراكس_فيكس_نهاية_من_تراك` | `mido.midifiles.tracks.fix_end_of_track` | دالة |
| `ميدو_ميديفيليس_تراكس_ميدي_تراك` | `mido.midifiles.tracks.MidiTrack` | دالة |
| `ميدو_ميديفيليس_تراكس_ميدي_تراك_انسخ` | `mido.midifiles.tracks.MidiTrack.copy` | دالة |
| `ميدو_ميديفيليس_تراكس_ميرج_تراكس` | `mido.midifiles.tracks.merge_tracks` | دالة |
| `ميدو_ميديفيليس_ميتا_أضف_ميتا_سبيك` | `mido.midifiles.meta.add_meta_spec` | دالة |
| `ميدو_ميديفيليس_ميتا_بويلد_ميتا_ميساج` | `mido.midifiles.meta.build_meta_message` | دالة |
| `ميدو_ميديفيليس_ميتا_تشيك_صحيح` | `mido.midifiles.meta.check_int` | دالة |
| `ميدو_ميديفيليس_ميتا_تشيك_نص` | `mido.midifiles.meta.check_str` | دالة |
| `ميدو_ميديفيليس_ميتا_ديكود_فاريابل_صحيح` | `mido.midifiles.meta.decode_variable_int` | دالة |
| `ميدو_ميديفيليس_ميتا_ديكود_نص` | `mido.midifiles.meta.decode_string` | دالة |
| `ميدو_ميديفيليس_ميتا_سيجنيد` | `mido.midifiles.meta.signed` | دالة |
| `ميدو_ميديفيليس_ميتا_مفتاح_سيجناتور_خطأ` | `mido.midifiles.meta.KeySignatureError` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_تشارسيت` | `mido.midifiles.meta.meta_charset` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك` | `mido.midifiles.meta.MetaSpec` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_تراك_اسم` | `mido.midifiles.meta.MetaSpec_track_name` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_تراك_اسم_ديكود` | `mido.midifiles.meta.MetaSpec_track_name.decode` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_تراك_اسم_ينكود` | `mido.midifiles.meta.MetaSpec_track_name.encode` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_تسلسل_رقم` | `mido.midifiles.meta.MetaSpec_sequence_number` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_تسلسل_رقم_تشيك` | `mido.midifiles.meta.MetaSpec_sequence_number.check` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_تسلسل_رقم_ديكود` | `mido.midifiles.meta.MetaSpec_sequence_number.decode` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_تسلسل_رقم_ينكود` | `mido.midifiles.meta.MetaSpec_sequence_number.encode` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_تشانيل_بريفيكس` | `mido.midifiles.meta.MetaSpec_channel_prefix` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_تشانيل_بريفيكس_تشيك` | `mido.midifiles.meta.MetaSpec_channel_prefix.check` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_تشانيل_بريفيكس_ديكود` | `mido.midifiles.meta.MetaSpec_channel_prefix.decode` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_تشانيل_بريفيكس_ينكود` | `mido.midifiles.meta.MetaSpec_channel_prefix.encode` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_تشيك` | `mido.midifiles.meta.MetaSpec.check` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_ديفيك_اسم` | `mido.midifiles.meta.MetaSpec_device_name` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_سمبت_وفسيت` | `mido.midifiles.meta.MetaSpec_smpte_offset` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_سمبت_وفسيت_تشيك` | `mido.midifiles.meta.MetaSpec_smpte_offset.check` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_سمبت_وفسيت_ديكود` | `mido.midifiles.meta.MetaSpec_smpte_offset.decode` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_سمبت_وفسيت_ينكود` | `mido.midifiles.meta.MetaSpec_smpte_offset.encode` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_سيكوينسير_سبيسيفيك` | `mido.midifiles.meta.MetaSpec_sequencer_specific` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_سيكوينسير_سبيسيفيك_ديكود` | `mido.midifiles.meta.MetaSpec_sequencer_specific.decode` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_سيكوينسير_سبيسيفيك_ينكود` | `mido.midifiles.meta.MetaSpec_sequencer_specific.encode` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_ضبط_تيمبو` | `mido.midifiles.meta.MetaSpec_set_tempo` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_ضبط_تيمبو_تشيك` | `mido.midifiles.meta.MetaSpec_set_tempo.check` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_ضبط_تيمبو_ديكود` | `mido.midifiles.meta.MetaSpec_set_tempo.decode` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_ضبط_تيمبو_ينكود` | `mido.midifiles.meta.MetaSpec_set_tempo.encode` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_كوبيريغت` | `mido.midifiles.meta.MetaSpec_copyright` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_كوي_ماركير` | `mido.midifiles.meta.MetaSpec_cue_marker` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_ليريكس` | `mido.midifiles.meta.MetaSpec_lyrics` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_ماركير` | `mido.midifiles.meta.MetaSpec_marker` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_مفتاح_سيجناتور` | `mido.midifiles.meta.MetaSpec_key_signature` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_مفتاح_سيجناتور_تشيك` | `mido.midifiles.meta.MetaSpec_key_signature.check` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_مفتاح_سيجناتور_ديكود` | `mido.midifiles.meta.MetaSpec_key_signature.decode` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_مفتاح_سيجناتور_ينكود` | `mido.midifiles.meta.MetaSpec_key_signature.encode` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_ميدي_بورت` | `mido.midifiles.meta.MetaSpec_midi_port` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_ميدي_بورت_تشيك` | `mido.midifiles.meta.MetaSpec_midi_port.check` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_ميدي_بورت_ديكود` | `mido.midifiles.meta.MetaSpec_midi_port.decode` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_ميدي_بورت_ينكود` | `mido.midifiles.meta.MetaSpec_midi_port.encode` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_نص` | `mido.midifiles.meta.MetaSpec_text` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_نص_تشيك` | `mido.midifiles.meta.MetaSpec_text.check` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_نص_ديكود` | `mido.midifiles.meta.MetaSpec_text.decode` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_نص_ينكود` | `mido.midifiles.meta.MetaSpec_text.encode` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_نهاية_من_تراك` | `mido.midifiles.meta.MetaSpec_end_of_track` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_نهاية_من_تراك_ديكود` | `mido.midifiles.meta.MetaSpec_end_of_track.decode` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_نهاية_من_تراك_ينكود` | `mido.midifiles.meta.MetaSpec_end_of_track.encode` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_وقت_سيجناتور` | `mido.midifiles.meta.MetaSpec_time_signature` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_وقت_سيجناتور_تشيك` | `mido.midifiles.meta.MetaSpec_time_signature.check` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_وقت_سيجناتور_ديكود` | `mido.midifiles.meta.MetaSpec_time_signature.decode` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_وقت_سيجناتور_ينكود` | `mido.midifiles.meta.MetaSpec_time_signature.encode` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_سبيك_ينسترومينت_اسم` | `mido.midifiles.meta.MetaSpec_instrument_name` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_ميساج` | `mido.midifiles.meta.MetaMessage` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_ميساج_انسخ` | `mido.midifiles.meta.MetaMessage.copy` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_ميساج_بايتات` | `mido.midifiles.meta.MetaMessage.bytes` | دالة |
| `ميدو_ميديفيليس_ميتا_ميتا_ميساج_فروم_بايتات` | `mido.midifiles.meta.MetaMessage.from_bytes` | دالة |
| `ميدو_ميديفيليس_ميتا_ونسيجنيد` | `mido.midifiles.meta.unsigned` | دالة |
| `ميدو_ميديفيليس_ميتا_ونكنون_ميتا_ميساج` | `mido.midifiles.meta.UnknownMetaMessage` | دالة |
| `ميدو_ميديفيليس_ميتا_ونكنون_ميتا_ميساج_بايتات` | `mido.midifiles.meta.UnknownMetaMessage.bytes` | دالة |
| `ميدو_ميديفيليس_ميتا_ينكود_فاريابل_صحيح` | `mido.midifiles.meta.encode_variable_int` | دالة |
| `ميدو_ميديفيليس_ميتا_ينكود_نص` | `mido.midifiles.meta.encode_string` | دالة |
| `ميدو_ميديفيليس_ميديفيليس_اقرأ_بايتات` | `mido.midifiles.midifiles.read_bytes` | دالة |
| `ميدو_ميديفيليس_ميديفيليس_اقرأ_بيت` | `mido.midifiles.midifiles.read_byte` | دالة |
| `ميدو_ميديفيليس_ميديفيليس_اقرأ_تراك` | `mido.midifiles.midifiles.read_track` | دالة |
| `ميدو_ميديفيليس_ميديفيليس_اقرأ_سيسيكس` | `mido.midifiles.midifiles.read_sysex` | دالة |
| `ميدو_ميديفيليس_ميديفيليس_اقرأ_فاريابل_صحيح` | `mido.midifiles.midifiles.read_variable_int` | دالة |
| `ميدو_ميديفيليس_ميديفيليس_اقرأ_مقطع_هيدير` | `mido.midifiles.midifiles.read_chunk_header` | دالة |
| `ميدو_ميديفيليس_ميديفيليس_اقرأ_ملف_هيدير` | `mido.midifiles.midifiles.read_file_header` | دالة |
| `ميدو_ميديفيليس_ميديفيليس_اقرأ_ميتا_ميساج` | `mido.midifiles.midifiles.read_meta_message` | دالة |
| `ميدو_ميديفيليس_ميديفيليس_اقرأ_ميساج` | `mido.midifiles.midifiles.read_message` | دالة |
| `ميدو_ميديفيليس_ميديفيليس_اكتب_تراك` | `mido.midifiles.midifiles.write_track` | دالة |
| `ميدو_ميديفيليس_ميديفيليس_اكتب_مقطع` | `mido.midifiles.midifiles.write_chunk` | دالة |
| `ميدو_ميديفيليس_ميديفيليس_برينت_بيت` | `mido.midifiles.midifiles.print_byte` | دالة |
| `ميدو_ميديفيليس_ميديفيليس_جلب_ثوانٍ_بير_تيك` | `mido.midifiles.midifiles.get_seconds_per_tick` | دالة |
| `ميدو_ميديفيليس_ميديفيليس_ديبوج_ملف_غلاف` | `mido.midifiles.midifiles.DebugFileWrapper` | دالة |
| `ميدو_ميديفيليس_ميديفيليس_ديبوج_ملف_غلاف_اقرأ` | `mido.midifiles.midifiles.DebugFileWrapper.read` | دالة |
| `ميدو_ميديفيليس_ميديفيليس_ديبوج_ملف_غلاف_تيل` | `mido.midifiles.midifiles.DebugFileWrapper.tell` | دالة |
| `ميدو_ميديفيليس_ميديفيليس_ميدي_ملف` | `mido.midifiles.midifiles.MidiFile` | دالة |
| `ميدو_ميديفيليس_ميديفيليس_ميدي_ملف_أضف_تراك` | `mido.midifiles.midifiles.MidiFile.add_track` | دالة |
| `ميدو_ميديفيليس_ميديفيليس_ميدي_ملف_برينت_تراكس` | `mido.midifiles.midifiles.MidiFile.print_tracks` | دالة |
| `ميدو_ميديفيليس_ميديفيليس_ميدي_ملف_بلي` | `mido.midifiles.midifiles.MidiFile.play` | دالة |
| `ميدو_ميديفيليس_ميديفيليس_ميدي_ملف_ساف` | `mido.midifiles.midifiles.MidiFile.save` | دالة |
| `ميدو_ميديفيليس_ونيتس_بم_2_تيمبو` | `mido.midifiles.units.bpm2tempo` | دالة |
| `ميدو_ميديفيليس_ونيتس_تيك_2_ثانية` | `mido.midifiles.units.tick2second` | دالة |
| `ميدو_ميديفيليس_ونيتس_تيمبو_2_بم` | `mido.midifiles.units.tempo2bpm` | دالة |
| `ميدو_ميديفيليس_ونيتس_ثانية_2_تيك` | `mido.midifiles.units.second2tick` | دالة |
| `ميدو_ميساجيس_تشيكس_تشيك_بوس` | `mido.messages.checks.check_pos` | دالة |
| `ميدو_ميساجيس_تشيكس_تشيك_بيانات` | `mido.messages.checks.check_data` | دالة |
| `ميدو_ميساجيس_تشيكس_تشيك_بيانات_بيت` | `mido.messages.checks.check_data_byte` | دالة |
| `ميدو_ميساجيس_تشيكس_تشيك_بيتش` | `mido.messages.checks.check_pitch` | دالة |
| `ميدو_ميساجيس_تشيكس_تشيك_تشانيل` | `mido.messages.checks.check_channel` | دالة |
| `ميدو_ميساجيس_تشيكس_تشيك_فرام_قيمة` | `mido.messages.checks.check_frame_value` | دالة |
| `ميدو_ميساجيس_تشيكس_تشيك_فرام_نوع` | `mido.messages.checks.check_frame_type` | دالة |
| `ميدو_ميساجيس_تشيكس_تشيك_قيمة` | `mido.messages.checks.check_value` | دالة |
| `ميدو_ميساجيس_تشيكس_تشيك_مسجديكت` | `mido.messages.checks.check_msgdict` | دالة |
| `ميدو_ميساجيس_تشيكس_تشيك_نوع` | `mido.messages.checks.check_type` | دالة |
| `ميدو_ميساجيس_تشيكس_تشيك_وقت` | `mido.messages.checks.check_time` | دالة |
| `ميدو_ميساجيس_ديكود_ديكود_ميساج` | `mido.messages.decode.decode_message` | دالة |
| `ميدو_ميساجيس_سبيكس_ماك_مسجديكت` | `mido.messages.specs.make_msgdict` | دالة |
| `ميدو_ميساجيس_سترينجس_مسج_2_نص` | `mido.messages.strings.msg2str` | دالة |
| `ميدو_ميساجيس_سترينجس_نص_2_مسج` | `mido.messages.strings.str2msg` | دالة |
| `ميدو_ميساجيس_ميساجيس_أساس_ميساج` | `mido.messages.messages.BaseMessage` | دالة |
| `ميدو_ميساجيس_ميساجيس_أساس_ميساج_انسخ` | `mido.messages.messages.BaseMessage.copy` | دالة |
| `ميدو_ميساجيس_ميساجيس_أساس_ميساج_بايتات` | `mido.messages.messages.BaseMessage.bytes` | دالة |
| `ميدو_ميساجيس_ميساجيس_أساس_ميساج_بين` | `mido.messages.messages.BaseMessage.bin` | دالة |
| `ميدو_ميساجيس_ميساجيس_أساس_ميساج_فروم_قاموس` | `mido.messages.messages.BaseMessage.from_dict` | دالة |
| `ميدو_ميساجيس_ميساجيس_أساس_ميساج_قاموس` | `mido.messages.messages.BaseMessage.dict` | دالة |
| `ميدو_ميساجيس_ميساجيس_أساس_ميساج_هيكس` | `mido.messages.messages.BaseMessage.hex` | دالة |
| `ميدو_ميساجيس_ميساجيس_أساس_ميساج_يس_ك` | `mido.messages.messages.BaseMessage.is_cc` | دالة |
| `ميدو_ميساجيس_ميساجيس_بارس_نص` | `mido.messages.messages.parse_string` | دالة |
| `ميدو_ميساجيس_ميساجيس_بارس_نص_تدفق` | `mido.messages.messages.parse_string_stream` | دالة |
| `ميدو_ميساجيس_ميساجيس_سيسيكس_بيانات` | `mido.messages.messages.SysexData` | دالة |
| `ميدو_ميساجيس_ميساجيس_فورمات_اس_نص` | `mido.messages.messages.format_as_string` | دالة |
| `ميدو_ميساجيس_ميساجيس_ميساج` | `mido.messages.messages.Message` | دالة |
| `ميدو_ميساجيس_ميساجيس_ميساج_انسخ` | `mido.messages.messages.Message.copy` | دالة |
| `ميدو_ميساجيس_ميساجيس_ميساج_بايتات` | `mido.messages.messages.Message.bytes` | دالة |
| `ميدو_ميساجيس_ميساجيس_ميساج_فروم_بايتات` | `mido.messages.messages.Message.from_bytes` | دالة |
| `ميدو_ميساجيس_ميساجيس_ميساج_فروم_نص` | `mido.messages.messages.Message.from_str` | دالة |
| `ميدو_ميساجيس_ميساجيس_ميساج_فروم_هيكس` | `mido.messages.messages.Message.from_hex` | دالة |
| `ميدو_ميساجيس_ينكود_ينكود_ميساج` | `mido.messages.encode.encode_message` | دالة |
| `ميدو_MAX_بيتشوهيل` | `mido.MAX_PITCHWHEEL` | ثابت |
| `ميدو_MAX_سونجبوس` | `mido.MAX_SONGPOS` | ثابت |
| `ميدو_MIN_بيتشوهيل` | `mido.MIN_PITCHWHEEL` | ثابت |
| `ميدو_MIN_سونجبوس` | `mido.MIN_SONGPOS` | ثابت |
| `ميدو_باكيندس_باكيند_افتراضي_باكيند` | `mido.backends.backend.DEFAULT_BACKEND` | ثابت |
| `ميدو_توكينيزير_SYSEX_END` | `mido.tokenizer.SYSEX_END` | ثابت |
| `ميدو_توكينيزير_SYSEX_START` | `mido.tokenizer.SYSEX_START` | ثابت |
| `ميدو_ميديفيليس_ميديفيليس_MAX_ميساج_طول` | `mido.midifiles.midifiles.MAX_MESSAGE_LENGTH` | ثابت |
| `ميدو_ميديفيليس_ميديفيليس_افتراضي_TEMPO` | `mido.midifiles.midifiles.DEFAULT_TEMPO` | ثابت |
| `ميدو_ميديفيليس_ميديفيليس_افتراضي_TICKS_PER_BEAT` | `mido.midifiles.midifiles.DEFAULT_TICKS_PER_BEAT` | ثابت |
| `ميدو_ميساجيس_MAX_بيتشوهيل` | `mido.messages.MAX_PITCHWHEEL` | ثابت |
| `ميدو_ميساجيس_MAX_سونجبوس` | `mido.messages.MAX_SONGPOS` | ثابت |
| `ميدو_ميساجيس_MIN_بيتشوهيل` | `mido.messages.MIN_PITCHWHEEL` | ثابت |
| `ميدو_ميساجيس_MIN_سونجبوس` | `mido.messages.MIN_SONGPOS` | ثابت |
| `ميدو_ميساجيس_تشيكس_MAX_بيتشوهيل` | `mido.messages.checks.MAX_PITCHWHEEL` | ثابت |
| `ميدو_ميساجيس_تشيكس_MAX_سونجبوس` | `mido.messages.checks.MAX_SONGPOS` | ثابت |
| `ميدو_ميساجيس_تشيكس_MIN_بيتشوهيل` | `mido.messages.checks.MIN_PITCHWHEEL` | ثابت |
| `ميدو_ميساجيس_تشيكس_MIN_سونجبوس` | `mido.messages.checks.MIN_SONGPOS` | ثابت |
| `ميدو_ميساجيس_ديكود_MIN_بيتشوهيل` | `mido.messages.decode.MIN_PITCHWHEEL` | ثابت |
| `ميدو_ميساجيس_ديكود_SYSEX_END` | `mido.messages.decode.SYSEX_END` | ثابت |
| `ميدو_ميساجيس_ديكود_SYSEX_START` | `mido.messages.decode.SYSEX_START` | ثابت |
| `ميدو_ميساجيس_سبيكس_MAX_بيتشوهيل` | `mido.messages.specs.MAX_PITCHWHEEL` | ثابت |
| `ميدو_ميساجيس_سبيكس_MAX_سونجبوس` | `mido.messages.specs.MAX_SONGPOS` | ثابت |
| `ميدو_ميساجيس_سبيكس_MIN_بيتشوهيل` | `mido.messages.specs.MIN_PITCHWHEEL` | ثابت |
| `ميدو_ميساجيس_سبيكس_MIN_سونجبوس` | `mido.messages.specs.MIN_SONGPOS` | ثابت |
| `ميدو_ميساجيس_سبيكس_SYSEX_END` | `mido.messages.specs.SYSEX_END` | ثابت |
| `ميدو_ميساجيس_سبيكس_SYSEX_START` | `mido.messages.specs.SYSEX_START` | ثابت |
| `ميدو_ميساجيس_ينكود_MIN_بيتشوهيل` | `mido.messages.encode.MIN_PITCHWHEEL` | ثابت |
