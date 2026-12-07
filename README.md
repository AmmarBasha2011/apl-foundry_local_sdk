# مكتبة foundry_local_sdk للغة APL

مكتبة foundry_local_sdk للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `foundry_local_sdk`.

## التثبيت

```
عمار مكتبة تحميل foundry_local_sdk
```

أو من داخل مشروعك:

```apl
استورد foundry_local_sdk
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `foundry_local_sdk`، فلازم تكون متسطبة:

```
pip install foundry-local-sdk
```

## الكلمات اللي بتضيفها

**234 عنصراً عربياً** (الدوال: 157، الثوابت: 77).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `فاوندري_لوكال_سدك_استثناء_فاوندري_لوكال_استثناء` | `foundry_local_sdk.exception.FoundryLocalException` | دالة |
| `فاوندري_لوكال_سدك_تسجيل_هيلبير_سجل_ليفيل` | `foundry_local_sdk.logging_helper.LogLevel` | دالة |
| `فاوندري_لوكال_سدك_تسجيل_هيلبير_ضبط_افتراضي_لوجير_سيفيريتي` | `foundry_local_sdk.logging_helper.set_default_logger_severity` | دالة |
| `فاوندري_لوكال_سدك_ريسبونس_ريسبونس` | `foundry_local_sdk.response.Response` | دالة |
| `فاوندري_لوكال_سدك_ريسبونس_ريسبونس_جلب_عنصر` | `foundry_local_sdk.response.Response.get_item` | دالة |
| `فاوندري_لوكال_سدك_ريسبونس_ريسبونس_جلب_وساج` | `foundry_local_sdk.response.Response.get_usage` | دالة |
| `فاوندري_لوكال_سدك_ريكويست_ريكويست` | `foundry_local_sdk.request.Request` | دالة |
| `فاوندري_لوكال_سدك_ريكويست_ريكويست_أضف_عنصر` | `foundry_local_sdk.request.Request.add_item` | دالة |
| `فاوندري_لوكال_سدك_ريكويست_ريكويست_جلب_عنصر` | `foundry_local_sdk.request.Request.get_item` | دالة |
| `فاوندري_لوكال_سدك_ريكويست_ريكويست_ضبط_خيارات` | `foundry_local_sdk.request.Request.set_options` | دالة |
| `فاوندري_لوكال_سدك_ريكويست_ريكويست_كانسيل` | `foundry_local_sdk.request.Request.cancel` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_تشويك_ديسيسيون_انسوير` | `foundry_local_sdk.session_types.ChoiceDecisionAnswer` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_تشويك_ديسيسيون_كويستيون` | `foundry_local_sdk.session_types.ChoiceDecisionQuestion` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_توكين_وساج` | `foundry_local_sdk.session_types.TokenUsage` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_تول_تشويك` | `foundry_local_sdk.session_types.ToolChoice` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_ديسيسيون_ريكويست` | `foundry_local_sdk.session_types.DecisionRequest` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_ديسيسيون_نتيجة` | `foundry_local_sdk.session_types.DecisionResult` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_ديسيسيون_وساج` | `foundry_local_sdk.session_types.DecisionUsage` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_رانكيد_كانديدات` | `foundry_local_sdk.session_types.RankedCandidate` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_رانكينج_ريكويست` | `foundry_local_sdk.session_types.RankingRequest` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_رانكينج_نتيجة` | `foundry_local_sdk.session_types.RankingResult` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_ريكويست_بريفليغت_نتيجة` | `foundry_local_sdk.session_types.RequestPreflightResult` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_ريكويست_خيارات` | `foundry_local_sdk.session_types.RequestOptions` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_ريكويست_خيارات_إلى_ناتيف_خيارات` | `foundry_local_sdk.session_types.RequestOptions.to_native_options` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_سكور_ديسيسيون_انسوير` | `foundry_local_sdk.session_types.ScoreDecisionAnswer` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_سكور_ديسيسيون_كويستيون` | `foundry_local_sdk.session_types.ScoreDecisionQuestion` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_سيرتش_خيارات` | `foundry_local_sdk.session_types.SearchOptions` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_فينيش_ريسون` | `foundry_local_sdk.session_types.FinishReason` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_ناول_ديسيسيون_انسوير` | `foundry_local_sdk.session_types.NoulDecisionAnswer` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_ناول_ديسيسيون_كويستيون` | `foundry_local_sdk.session_types.NoulDecisionQuestion` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_اوديو_سيسيون` | `foundry_local_sdk.session.AudioSession` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_تشات_سيسيون` | `foundry_local_sdk.session.ChatSession` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_تشات_سيسيون_أضف_تول_ديفينيتيون` | `foundry_local_sdk.session.ChatSession.add_tool_definition` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_تشات_سيسيون_أضف_كوستوم_تول_ديفينيتيون` | `foundry_local_sdk.session.ChatSession.add_custom_tool_definition` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_تشات_سيسيون_احذف_تول_ديفينيتيون` | `foundry_local_sdk.session.ChatSession.remove_tool_definition` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_تشات_سيسيون_بريفليغت_ريكويست` | `foundry_local_sdk.session.ChatSession.preflight_request` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_تشات_سيسيون_وندو_تورنس` | `foundry_local_sdk.session.ChatSession.undo_turns` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_ديسيسيون_سيسيون` | `foundry_local_sdk.session.DecisionSession` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_ديسيسيون_سيسيون_ديسيد` | `foundry_local_sdk.session.DecisionSession.decide` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_رانكينج_سيسيون` | `foundry_local_sdk.session.RankingSession` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_رانكينج_سيسيون_رانك` | `foundry_local_sdk.session.RankingSession.rank` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_ستريمينج_ريسبونس` | `foundry_local_sdk.session.StreamingResponse` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_سيسيون` | `foundry_local_sdk.session.Session` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_سيسيون_بروسيس_ريكويست` | `foundry_local_sdk.session.Session.process_request` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_سيسيون_بروسيس_ستريمينج_ريكويست` | `foundry_local_sdk.session.Session.process_streaming_request` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_سيسيون_ضبط_خيارات` | `foundry_local_sdk.session.Session.set_options` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_سيسيون_ضبط_ستريمينج` | `foundry_local_sdk.session.Session.set_streaming` | دالة |
| `فاوندري_لوكال_سدك_سيسيون_يمبيدينجس_سيسيون` | `foundry_local_sdk.session.EmbeddingsSession` | دالة |
| `فاوندري_لوكال_سدك_عناصر_اوديو_عنصر` | `foundry_local_sdk.items.AudioItem` | دالة |
| `فاوندري_لوكال_سدك_عناصر_اوديو_عنصر_إنشاء_فورمات_ديسكريبتور` | `foundry_local_sdk.items.AudioItem.create_format_descriptor` | دالة |
| `فاوندري_لوكال_سدك_عناصر_اوديو_عنصر_فروم_وري` | `foundry_local_sdk.items.AudioItem.from_uri` | دالة |
| `فاوندري_لوكال_سدك_عناصر_بايتات_عنصر` | `foundry_local_sdk.items.BytesItem` | دالة |
| `فاوندري_لوكال_سدك_عناصر_تول_استدعاء_عنصر` | `foundry_local_sdk.items.ToolCallItem` | دالة |
| `فاوندري_لوكال_سدك_عناصر_تول_نتيجة_عنصر` | `foundry_local_sdk.items.ToolResultItem` | دالة |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع` | `foundry_local_sdk.items.TensorDataType` | دالة |
| `فاوندري_لوكال_سدك_عناصر_تينسور_عنصر` | `foundry_local_sdk.items.TensorItem` | دالة |
| `فاوندري_لوكال_سدك_عناصر_سبيتش_سيجمينت_عنصر` | `foundry_local_sdk.items.SpeechSegmentItem` | دالة |
| `فاوندري_لوكال_سدك_عناصر_سبيتش_سيجمينت_كيند` | `foundry_local_sdk.items.SpeechSegmentKind` | دالة |
| `فاوندري_لوكال_سدك_عناصر_سبيتش_كلمة` | `foundry_local_sdk.items.SpeechWord` | دالة |
| `فاوندري_لوكال_سدك_عناصر_سبيتش_نتيجة_عنصر` | `foundry_local_sdk.items.SpeechResultItem` | دالة |
| `فاوندري_لوكال_سدك_عناصر_عنصر` | `foundry_local_sdk.items.Item` | دالة |
| `فاوندري_لوكال_سدك_عناصر_عنصر_فروم_ناتيف` | `foundry_local_sdk.items.Item.from_native` | دالة |
| `فاوندري_لوكال_سدك_عناصر_عنصر_نوع` | `foundry_local_sdk.items.ItemType` | دالة |
| `فاوندري_لوكال_سدك_عناصر_ميساج_رول` | `foundry_local_sdk.items.MessageRole` | دالة |
| `فاوندري_لوكال_سدك_عناصر_ميساج_عنصر` | `foundry_local_sdk.items.MessageItem` | دالة |
| `فاوندري_لوكال_سدك_عناصر_ميساج_عنصر_اسيستانت` | `foundry_local_sdk.items.MessageItem.assistant` | دالة |
| `فاوندري_لوكال_سدك_عناصر_ميساج_عنصر_جلب_سيمبل_نص` | `foundry_local_sdk.items.MessageItem.get_simple_text` | دالة |
| `فاوندري_لوكال_سدك_عناصر_ميساج_عنصر_ديفيلوبير` | `foundry_local_sdk.items.MessageItem.developer` | دالة |
| `فاوندري_لوكال_سدك_عناصر_ميساج_عنصر_سيستيم` | `foundry_local_sdk.items.MessageItem.system` | دالة |
| `فاوندري_لوكال_سدك_عناصر_ميساج_عنصر_هل_سيمبل_نص` | `foundry_local_sdk.items.MessageItem.is_simple_text` | دالة |
| `فاوندري_لوكال_سدك_عناصر_ميساج_عنصر_وسير` | `foundry_local_sdk.items.MessageItem.user` | دالة |
| `فاوندري_لوكال_سدك_عناصر_نص_عنصر` | `foundry_local_sdk.items.TextItem` | دالة |
| `فاوندري_لوكال_سدك_عناصر_نص_عنصر_نوع` | `foundry_local_sdk.items.TextItemType` | دالة |
| `فاوندري_لوكال_سدك_عناصر_يماج_عنصر` | `foundry_local_sdk.items.ImageItem` | دالة |
| `فاوندري_لوكال_سدك_عناصر_يماج_عنصر_فروم_وري` | `foundry_local_sdk.items.ImageItem.from_uri` | دالة |
| `فاوندري_لوكال_سدك_عنصر_كويوي_عنصر_كويوي` | `foundry_local_sdk.item_queue.ItemQueue` | دالة |
| `فاوندري_لوكال_سدك_عنصر_كويوي_عنصر_كويوي_بوش` | `foundry_local_sdk.item_queue.ItemQueue.push` | دالة |
| `فاوندري_لوكال_سدك_عنصر_كويوي_عنصر_كويوي_تري_اسحب` | `foundry_local_sdk.item_queue.ItemQueue.try_pop` | دالة |
| `فاوندري_لوكال_سدك_عنصر_كويوي_عنصر_كويوي_مارك_فينيشيد` | `foundry_local_sdk.item_queue.ItemQueue.mark_finished` | دالة |
| `فاوندري_لوكال_سدك_فاوندري_لوكال_ماناجير_فاوندري_لوكال_ماناجير` | `foundry_local_sdk.foundry_local_manager.FoundryLocalManager` | دالة |
| `فاوندري_لوكال_سدك_فاوندري_لوكال_ماناجير_فاوندري_لوكال_ماناجير_أغلق` | `foundry_local_sdk.foundry_local_manager.FoundryLocalManager.close` | دالة |
| `فاوندري_لوكال_سدك_فاوندري_لوكال_ماناجير_فاوندري_لوكال_ماناجير_إيقاف_ويب_سيرفيك` | `foundry_local_sdk.foundry_local_manager.FoundryLocalManager.stop_web_service` | دالة |
| `فاوندري_لوكال_سدك_فاوندري_لوكال_ماناجير_فاوندري_لوكال_ماناجير_بدء_ويب_سيرفيك` | `foundry_local_sdk.foundry_local_manager.FoundryLocalManager.start_web_service` | دالة |
| `فاوندري_لوكال_سدك_فاوندري_لوكال_ماناجير_فاوندري_لوكال_ماناجير_جلب_كاتالوج` | `foundry_local_sdk.foundry_local_manager.FoundryLocalManager.get_catalog` | دالة |
| `فاوندري_لوكال_سدك_فاوندري_لوكال_ماناجير_فاوندري_لوكال_ماناجير_دونلود_اند_ريجيستير_يبس` | `foundry_local_sdk.foundry_local_manager.FoundryLocalManager.download_and_register_eps` | دالة |
| `فاوندري_لوكال_سدك_فاوندري_لوكال_ماناجير_فاوندري_لوكال_ماناجير_ديسكوفير_يبس` | `foundry_local_sdk.foundry_local_manager.FoundryLocalManager.discover_eps` | دالة |
| `فاوندري_لوكال_سدك_فاوندري_لوكال_ماناجير_فاوندري_لوكال_ماناجير_شوتدون` | `foundry_local_sdk.foundry_local_manager.FoundryLocalManager.shutdown` | دالة |
| `فاوندري_لوكال_سدك_فاوندري_لوكال_ماناجير_فاوندري_لوكال_ماناجير_هل_شوتدون_ريكويستيد` | `foundry_local_sdk.foundry_local_manager.FoundryLocalManager.is_shutdown_requested` | دالة |
| `فاوندري_لوكال_سدك_فاوندري_لوكال_ماناجير_فاوندري_لوكال_ماناجير_ينيتياليز` | `foundry_local_sdk.foundry_local_manager.FoundryLocalManager.initialize` | دالة |
| `فاوندري_لوكال_سدك_كاتالوج_كاتالوج` | `foundry_local_sdk.catalog.Catalog` | دالة |
| `فاوندري_لوكال_سدك_كاتالوج_كاتالوج_جلب_لاتيست_فيرسيون` | `foundry_local_sdk.catalog.Catalog.get_latest_version` | دالة |
| `فاوندري_لوكال_سدك_كاتالوج_كاتالوج_جلب_لوديد_موديلس` | `foundry_local_sdk.catalog.Catalog.get_loaded_models` | دالة |
| `فاوندري_لوكال_سدك_كاتالوج_كاتالوج_جلب_مخزّن_موديلس` | `foundry_local_sdk.catalog.Catalog.get_cached_models` | دالة |
| `فاوندري_لوكال_سدك_كاتالوج_كاتالوج_جلب_موديل` | `foundry_local_sdk.catalog.Catalog.get_model` | دالة |
| `فاوندري_لوكال_سدك_كاتالوج_كاتالوج_جلب_موديل_فاريانت` | `foundry_local_sdk.catalog.Catalog.get_model_variant` | دالة |
| `فاوندري_لوكال_سدك_كاتالوج_كاتالوج_جلب_موديل_فيرسيونس` | `foundry_local_sdk.catalog.Catalog.get_model_versions` | دالة |
| `فاوندري_لوكال_سدك_كاتالوج_كاتالوج_ريجيستير_موديل` | `foundry_local_sdk.catalog.Catalog.register_model` | دالة |
| `فاوندري_لوكال_سدك_كاتالوج_كاتالوج_قائمة_موديلس` | `foundry_local_sdk.catalog.Catalog.list_models` | دالة |
| `فاوندري_لوكال_سدك_كاتالوج_كاتالوج_نوع` | `foundry_local_sdk.catalog.CatalogType` | دالة |
| `فاوندري_لوكال_سدك_كاتالوج_كاتالوج_ونريجيستير_موديل` | `foundry_local_sdk.catalog.Catalog.unregister_model` | دالة |
| `فاوندري_لوكال_سدك_كونفيجوراتيون_كونفيجوراتيون` | `foundry_local_sdk.configuration.Configuration` | دالة |
| `فاوندري_لوكال_سدك_كونفيجوراتيون_كونفيجوراتيون_اس_ديكتيوناري` | `foundry_local_sdk.configuration.Configuration.as_dictionary` | دالة |
| `فاوندري_لوكال_سدك_كونفيجوراتيون_كونفيجوراتيون_فاليدات` | `foundry_local_sdk.configuration.Configuration.validate` | دالة |
| `فاوندري_لوكال_سدك_موديل_معلومات_باراميتير` | `foundry_local_sdk.model_info.Parameter` | دالة |
| `فاوندري_لوكال_سدك_موديل_معلومات_برومبت_تيمبلات` | `foundry_local_sdk.model_info.PromptTemplate` | دالة |
| `فاوندري_لوكال_سدك_موديل_معلومات_ديفيك_نوع` | `foundry_local_sdk.model_info.DeviceType` | دالة |
| `فاوندري_لوكال_سدك_موديل_معلومات_رونتيم` | `foundry_local_sdk.model_info.Runtime` | دالة |
| `فاوندري_لوكال_سدك_موديل_معلومات_موديل_سيتينجس` | `foundry_local_sdk.model_info.ModelSettings` | دالة |
| `فاوندري_لوكال_سدك_موديل_معلومات_موديل_معلومات` | `foundry_local_sdk.model_info.ModelInfo` | دالة |
| `فاوندري_لوكال_سدك_موديل_معلومات_موديل_معلومات_بويلدير` | `foundry_local_sdk.model_info.ModelInfoBuilder` | دالة |
| `فاوندري_لوكال_سدك_موديل_معلومات_موديل_معلومات_بويلدير_أغلق` | `foundry_local_sdk.model_info.ModelInfoBuilder.close` | دالة |
| `فاوندري_لوكال_سدك_موديل_معلومات_موديل_معلومات_بويلدير_جلب_صحيح_بروبيرتي` | `foundry_local_sdk.model_info.ModelInfoBuilder.get_int_property` | دالة |
| `فاوندري_لوكال_سدك_موديل_معلومات_موديل_معلومات_بويلدير_جلب_نص_بروبيرتي` | `foundry_local_sdk.model_info.ModelInfoBuilder.get_string_property` | دالة |
| `فاوندري_لوكال_سدك_موديل_معلومات_موديل_معلومات_بويلدير_ضبط_صحيح_بروبيرتي` | `foundry_local_sdk.model_info.ModelInfoBuilder.set_int_property` | دالة |
| `فاوندري_لوكال_سدك_موديل_معلومات_موديل_معلومات_بويلدير_ضبط_نص_بروبيرتي` | `foundry_local_sdk.model_info.ModelInfoBuilder.set_string_property` | دالة |
| `فاوندري_لوكال_سدك_موديل_معلومات_موديل_معلومات_جلب_صحيح_بروبيرتي` | `foundry_local_sdk.model_info.ModelInfo.get_int_property` | دالة |
| `فاوندري_لوكال_سدك_موديل_معلومات_موديل_معلومات_جلب_نص_بروبيرتي` | `foundry_local_sdk.model_info.ModelInfo.get_string_property` | دالة |
| `فاوندري_لوكال_سدك_وبيني_اوديو_كلينت_اوديو_ترانسكريبتيون_ريسبونس` | `foundry_local_sdk.openai.audio_client.AudioTranscriptionResponse` | دالة |
| `فاوندري_لوكال_سدك_وبيني_اوديو_كلينت_اوديو_سيتينجس` | `foundry_local_sdk.openai.audio_client.AudioSettings` | دالة |
| `فاوندري_لوكال_سدك_وبيني_اوديو_كلينت_اوديو_كلينت` | `foundry_local_sdk.openai.audio_client.AudioClient` | دالة |
| `فاوندري_لوكال_سدك_وبيني_اوديو_كلينت_اوديو_كلينت_إنشاء_ليف_ترانسكريبتيون_سيسيون` | `foundry_local_sdk.openai.audio_client.AudioClient.create_live_transcription_session` | دالة |
| `فاوندري_لوكال_سدك_وبيني_اوديو_كلينت_اوديو_كلينت_ترانسكريب` | `foundry_local_sdk.openai.audio_client.AudioClient.transcribe` | دالة |
| `فاوندري_لوكال_سدك_وبيني_اوديو_كلينت_اوديو_كلينت_ترانسكريب_ستريمينج` | `foundry_local_sdk.openai.audio_client.AudioClient.transcribe_streaming` | دالة |
| `فاوندري_لوكال_سدك_وبيني_تشات_كلينت_تشات_كلينت` | `foundry_local_sdk.openai.chat_client.ChatClient` | دالة |
| `فاوندري_لوكال_سدك_وبيني_تشات_كلينت_تشات_كلينت_سيتينجس` | `foundry_local_sdk.openai.chat_client.ChatClientSettings` | دالة |
| `فاوندري_لوكال_سدك_وبيني_تشات_كلينت_تشات_كلينت_كومبليت_تشات` | `foundry_local_sdk.openai.chat_client.ChatClient.complete_chat` | دالة |
| `فاوندري_لوكال_سدك_وبيني_تشات_كلينت_تشات_كلينت_كومبليت_ستريمينج_تشات` | `foundry_local_sdk.openai.chat_client.ChatClient.complete_streaming_chat` | دالة |
| `فاوندري_لوكال_سدك_وبيني_ليف_اوديو_أنواع_ترانسكريبتيون_كونتينت_جزء` | `foundry_local_sdk.openai.live_audio_types.TranscriptionContentPart` | دالة |
| `فاوندري_لوكال_سدك_وبيني_ليف_اوديو_أنواع_كور_خطأ_ريسبونس` | `foundry_local_sdk.openai.live_audio_types.CoreErrorResponse` | دالة |
| `فاوندري_لوكال_سدك_وبيني_ليف_اوديو_أنواع_كور_خطأ_ريسبونس_تري_بارس` | `foundry_local_sdk.openai.live_audio_types.CoreErrorResponse.try_parse` | دالة |
| `فاوندري_لوكال_سدك_وبيني_ليف_اوديو_أنواع_ليف_اوديو_ترانسكريبتيون_خيارات` | `foundry_local_sdk.openai.live_audio_types.LiveAudioTranscriptionOptions` | دالة |
| `فاوندري_لوكال_سدك_وبيني_ليف_اوديو_أنواع_ليف_اوديو_ترانسكريبتيون_خيارات_سنابشوت` | `foundry_local_sdk.openai.live_audio_types.LiveAudioTranscriptionOptions.snapshot` | دالة |
| `فاوندري_لوكال_سدك_وبيني_ليف_اوديو_أنواع_ليف_اوديو_ترانسكريبتيون_ريسبونس` | `foundry_local_sdk.openai.live_audio_types.LiveAudioTranscriptionResponse` | دالة |
| `فاوندري_لوكال_سدك_وبيني_ليف_اوديو_أنواع_ليف_اوديو_ترانسكريبتيون_ريسبونس_فروم_جسون` | `foundry_local_sdk.openai.live_audio_types.LiveAudioTranscriptionResponse.from_json` | دالة |
| `فاوندري_لوكال_سدك_وبيني_ليف_اوديو_سيسيون_ليف_اوديو_ترانسكريبتيون_سيسيون` | `foundry_local_sdk.openai.live_audio_session.LiveAudioTranscriptionSession` | دالة |
| `فاوندري_لوكال_سدك_وبيني_ليف_اوديو_سيسيون_ليف_اوديو_ترانسكريبتيون_سيسيون_أغلق` | `foundry_local_sdk.openai.live_audio_session.LiveAudioTranscriptionSession.close` | دالة |
| `فاوندري_لوكال_سدك_وبيني_ليف_اوديو_سيسيون_ليف_اوديو_ترانسكريبتيون_سيسيون_ألحق` | `foundry_local_sdk.openai.live_audio_session.LiveAudioTranscriptionSession.append` | دالة |
| `فاوندري_لوكال_سدك_وبيني_ليف_اوديو_سيسيون_ليف_اوديو_ترانسكريبتيون_سيسيون_إيقاف` | `foundry_local_sdk.openai.live_audio_session.LiveAudioTranscriptionSession.stop` | دالة |
| `فاوندري_لوكال_سدك_وبيني_ليف_اوديو_سيسيون_ليف_اوديو_ترانسكريبتيون_سيسيون_بدء` | `foundry_local_sdk.openai.live_audio_session.LiveAudioTranscriptionSession.start` | دالة |
| `فاوندري_لوكال_سدك_وبيني_ليف_اوديو_سيسيون_ليف_اوديو_ترانسكريبتيون_سيسيون_جلب_تدفق` | `foundry_local_sdk.openai.live_audio_session.LiveAudioTranscriptionSession.get_stream` | دالة |
| `فاوندري_لوكال_سدك_وبيني_يمبيدينج_كلينت_يمبيدينج_كلينت` | `foundry_local_sdk.openai.embedding_client.EmbeddingClient` | دالة |
| `فاوندري_لوكال_سدك_وبيني_يمبيدينج_كلينت_يمبيدينج_كلينت_جينيرات_يمبيدينج` | `foundry_local_sdk.openai.embedding_client.EmbeddingClient.generate_embedding` | دالة |
| `فاوندري_لوكال_سدك_وبيني_يمبيدينج_كلينت_يمبيدينج_كلينت_جينيرات_يمبيدينجس` | `foundry_local_sdk.openai.embedding_client.EmbeddingClient.generate_embeddings` | دالة |
| `فاوندري_لوكال_سدك_يب_أنواع_يب_دونلود_نتيجة` | `foundry_local_sdk.ep_types.EpDownloadResult` | دالة |
| `فاوندري_لوكال_سدك_يب_أنواع_يب_معلومات` | `foundry_local_sdk.ep_types.EpInfo` | دالة |
| `فاوندري_لوكال_سدك_يموديل_I_موديل` | `foundry_local_sdk.imodel.IModel` | دالة |
| `فاوندري_لوكال_سدك_يموديل_I_موديل_احذف_فروم_ذاكرة_مؤقتة` | `foundry_local_sdk.imodel.IModel.remove_from_cache` | دالة |
| `فاوندري_لوكال_سدك_يموديل_I_موديل_جلب_اوديو_كلينت` | `foundry_local_sdk.imodel.IModel.get_audio_client` | دالة |
| `فاوندري_لوكال_سدك_يموديل_I_موديل_جلب_تشات_كلينت` | `foundry_local_sdk.imodel.IModel.get_chat_client` | دالة |
| `فاوندري_لوكال_سدك_يموديل_I_موديل_جلب_صحيح_بروبيرتي` | `foundry_local_sdk.imodel.IModel.get_int_property` | دالة |
| `فاوندري_لوكال_سدك_يموديل_I_موديل_جلب_مسار` | `foundry_local_sdk.imodel.IModel.get_path` | دالة |
| `فاوندري_لوكال_سدك_يموديل_I_موديل_جلب_نص_بروبيرتي` | `foundry_local_sdk.imodel.IModel.get_string_property` | دالة |
| `فاوندري_لوكال_سدك_يموديل_I_موديل_جلب_يمبيدينج_كلينت` | `foundry_local_sdk.imodel.IModel.get_embedding_client` | دالة |
| `فاوندري_لوكال_سدك_يموديل_I_موديل_حمّل` | `foundry_local_sdk.imodel.IModel.load` | دالة |
| `فاوندري_لوكال_سدك_يموديل_I_موديل_دونلود` | `foundry_local_sdk.imodel.IModel.download` | دالة |
| `فاوندري_لوكال_سدك_يموديل_I_موديل_سيليكت_فاريانت` | `foundry_local_sdk.imodel.IModel.select_variant` | دالة |
| `فاوندري_لوكال_سدك_يموديل_I_موديل_ونلود` | `foundry_local_sdk.imodel.IModel.unload` | دالة |
| `فاوندري_لوكال_سدك_تسجيل_هيلبير_سجل_ليفيل_DEBUG` | `foundry_local_sdk.logging_helper.LogLevel.DEBUG` | ثابت |
| `فاوندري_لوكال_سدك_تسجيل_هيلبير_سجل_ليفيل_ERROR` | `foundry_local_sdk.logging_helper.LogLevel.ERROR` | ثابت |
| `فاوندري_لوكال_سدك_تسجيل_هيلبير_سجل_ليفيل_FATAL` | `foundry_local_sdk.logging_helper.LogLevel.FATAL` | ثابت |
| `فاوندري_لوكال_سدك_تسجيل_هيلبير_سجل_ليفيل_فيربوس` | `foundry_local_sdk.logging_helper.LogLevel.VERBOSE` | ثابت |
| `فاوندري_لوكال_سدك_تسجيل_هيلبير_سجل_ليفيل_وارنينج` | `foundry_local_sdk.logging_helper.LogLevel.WARNING` | ثابت |
| `فاوندري_لوكال_سدك_تسجيل_هيلبير_سجل_ليفيل_ينفورماتيون` | `foundry_local_sdk.logging_helper.LogLevel.INFORMATION` | ثابت |
| `فاوندري_لوكال_سدك_ريسبونس_TYPE_تشيكينج` | `foundry_local_sdk.response.TYPE_CHECKING` | ثابت |
| `فاوندري_لوكال_سدك_ريكويست_TYPE_تشيكينج` | `foundry_local_sdk.request.TYPE_CHECKING` | ثابت |
| `فاوندري_لوكال_سدك_سيسيون_TYPE_تشيكينج` | `foundry_local_sdk.session.TYPE_CHECKING` | ثابت |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_تول_تشويك_AUTO` | `foundry_local_sdk.session_types.ToolChoice.AUTO` | ثابت |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_تول_تشويك_NONE` | `foundry_local_sdk.session_types.ToolChoice.NONE` | ثابت |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_تول_تشويك_ريكويريد` | `foundry_local_sdk.session_types.ToolChoice.REQUIRED` | ثابت |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_فينيش_ريسون_ERROR` | `foundry_local_sdk.session_types.FinishReason.ERROR` | ثابت |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_فينيش_ريسون_NONE` | `foundry_local_sdk.session_types.FinishReason.NONE` | ثابت |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_فينيش_ريسون_STOP` | `foundry_local_sdk.session_types.FinishReason.STOP` | ثابت |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_فينيش_ريسون_TOOL_CALLS` | `foundry_local_sdk.session_types.FinishReason.TOOL_CALLS` | ثابت |
| `فاوندري_لوكال_سدك_سيسيون_أنواع_فينيش_ريسون_طول` | `foundry_local_sdk.session_types.FinishReason.LENGTH` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_BOOL` | `foundry_local_sdk.items.TensorDataType.BOOL` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_FLOAT` | `foundry_local_sdk.items.TensorDataType.FLOAT` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_INT16` | `foundry_local_sdk.items.TensorDataType.INT16` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_INT32` | `foundry_local_sdk.items.TensorDataType.INT32` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_INT4` | `foundry_local_sdk.items.TensorDataType.INT4` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_INT64` | `foundry_local_sdk.items.TensorDataType.INT64` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_INT8` | `foundry_local_sdk.items.TensorDataType.INT8` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_UINT4` | `foundry_local_sdk.items.TensorDataType.UINT4` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_UINT8` | `foundry_local_sdk.items.TensorDataType.UINT8` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_بفلوت16` | `foundry_local_sdk.items.TensorDataType.BFLOAT16` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_داوبل` | `foundry_local_sdk.items.TensorDataType.DOUBLE` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_فلوت16` | `foundry_local_sdk.items.TensorDataType.FLOAT16` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_فلوت4ي2م1` | `foundry_local_sdk.items.TensorDataType.FLOAT4E2M1` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_فلوت8ي4م3فن` | `foundry_local_sdk.items.TensorDataType.FLOAT8E4M3FN` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_فلوت8ي4م3فنوز` | `foundry_local_sdk.items.TensorDataType.FLOAT8E4M3FNUZ` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_فلوت8ي5م2` | `foundry_local_sdk.items.TensorDataType.FLOAT8E5M2` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_فلوت8ي5م2فنوز` | `foundry_local_sdk.items.TensorDataType.FLOAT8E5M2FNUZ` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_فلوت8ي8م0` | `foundry_local_sdk.items.TensorDataType.FLOAT8E8M0` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_كومبليكس128` | `foundry_local_sdk.items.TensorDataType.COMPLEX128` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_كومبليكس64` | `foundry_local_sdk.items.TensorDataType.COMPLEX64` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_نص` | `foundry_local_sdk.items.TensorDataType.STRING` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_ونديفينيد` | `foundry_local_sdk.items.TensorDataType.UNDEFINED` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_وينت16` | `foundry_local_sdk.items.TensorDataType.UINT16` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_وينت32` | `foundry_local_sdk.items.TensorDataType.UINT32` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_تينسور_بيانات_نوع_وينت64` | `foundry_local_sdk.items.TensorDataType.UINT64` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_سبيتش_سيجمينت_كيند_FINAL` | `foundry_local_sdk.items.SpeechSegmentKind.FINAL` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_سبيتش_سيجمينت_كيند_NONE` | `foundry_local_sdk.items.SpeechSegmentKind.NONE` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_سبيتش_سيجمينت_كيند_بارتيال` | `foundry_local_sdk.items.SpeechSegmentKind.PARTIAL` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_عنصر_نوع_AUDIO` | `foundry_local_sdk.items.ItemType.AUDIO` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_عنصر_نوع_BYTES` | `foundry_local_sdk.items.ItemType.BYTES` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_عنصر_نوع_IMAGE` | `foundry_local_sdk.items.ItemType.IMAGE` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_عنصر_نوع_QUEUE` | `foundry_local_sdk.items.ItemType.QUEUE` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_عنصر_نوع_TEXT` | `foundry_local_sdk.items.ItemType.TEXT` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_عنصر_نوع_TOOL_CALL` | `foundry_local_sdk.items.ItemType.TOOL_CALL` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_عنصر_نوع_TOOL_نتيجة` | `foundry_local_sdk.items.ItemType.TOOL_RESULT` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_عنصر_نوع_تينسور` | `foundry_local_sdk.items.ItemType.TENSOR` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_عنصر_نوع_سبيتش_سيجمينت` | `foundry_local_sdk.items.ItemType.SPEECH_SEGMENT` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_عنصر_نوع_سبيتش_نتيجة` | `foundry_local_sdk.items.ItemType.SPEECH_RESULT` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_عنصر_نوع_ميساج` | `foundry_local_sdk.items.ItemType.MESSAGE` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_عنصر_نوع_ونكنون` | `foundry_local_sdk.items.ItemType.UNKNOWN` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_ميساج_رول_NONE` | `foundry_local_sdk.items.MessageRole.NONE` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_ميساج_رول_TOOL` | `foundry_local_sdk.items.MessageRole.TOOL` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_ميساج_رول_USER` | `foundry_local_sdk.items.MessageRole.USER` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_ميساج_رول_اسيستانت` | `foundry_local_sdk.items.MessageRole.ASSISTANT` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_ميساج_رول_ديفيلوبير` | `foundry_local_sdk.items.MessageRole.DEVELOPER` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_ميساج_رول_سيستيم` | `foundry_local_sdk.items.MessageRole.SYSTEM` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_نص_عنصر_نوع_افتراضي` | `foundry_local_sdk.items.TextItemType.DEFAULT` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_نص_عنصر_نوع_ريسونينج` | `foundry_local_sdk.items.TextItemType.REASONING` | ثابت |
| `فاوندري_لوكال_سدك_عناصر_نص_عنصر_نوع_وبيني_JSON` | `foundry_local_sdk.items.TextItemType.OPENAI_JSON` | ثابت |
| `فاوندري_لوكال_سدك_كاتالوج_كاتالوج_نوع_AZURE_ريجيستري` | `foundry_local_sdk.catalog.CatalogType.AZURE_REGISTRY` | ثابت |
| `فاوندري_لوكال_سدك_كاتالوج_كاتالوج_نوع_LOCAL` | `foundry_local_sdk.catalog.CatalogType.LOCAL` | ثابت |
| `فاوندري_لوكال_سدك_كاتالوج_كاتالوج_نوع_بوبليك` | `foundry_local_sdk.catalog.CatalogType.PUBLIC` | ثابت |
| `فاوندري_لوكال_سدك_موديل_معلومات_ديفيك_نوع_CPU` | `foundry_local_sdk.model_info.DeviceType.CPU` | ثابت |
| `فاوندري_لوكال_سدك_موديل_معلومات_ديفيك_نوع_GPU` | `foundry_local_sdk.model_info.DeviceType.GPU` | ثابت |
| `فاوندري_لوكال_سدك_موديل_معلومات_ديفيك_نوع_NPU` | `foundry_local_sdk.model_info.DeviceType.NPU` | ثابت |
| `فاوندري_لوكال_سدك_وبيني_اوديو_كلينت_TYPE_تشيكينج` | `foundry_local_sdk.openai.audio_client.TYPE_CHECKING` | ثابت |
| `فاوندري_لوكال_سدك_وبيني_تشات_كلينت_TYPE_تشيكينج` | `foundry_local_sdk.openai.chat_client.TYPE_CHECKING` | ثابت |
| `فاوندري_لوكال_سدك_وبيني_ليف_اوديو_سيسيون_TYPE_تشيكينج` | `foundry_local_sdk.openai.live_audio_session.TYPE_CHECKING` | ثابت |
| `فاوندري_لوكال_سدك_وبيني_يمبيدينج_كلينت_TYPE_تشيكينج` | `foundry_local_sdk.openai.embedding_client.TYPE_CHECKING` | ثابت |
| `فاوندري_لوكال_سدك_يموديل_TYPE_تشيكينج` | `foundry_local_sdk.imodel.TYPE_CHECKING` | ثابت |
