## v1.9.9
• совместимость с exteraGram / AyuGram 13.5.0: `resolveUsername` в блоке канала автора переведён на `TLMethod_contacts_resolveUsername` (с fallback на `TLRPC$TL_contacts_resolveUsername`)

## v1.9.8
• добавлена совместимость с exteraGram / AyuGram 13.5.0 (поддержка `org.telegram.tlgen.TLMethod_account_updateProfile` с откатом на `TL_account$updateProfile`)

## v1.9.7
• обновлена минимальная поддерживаемая версия до 13.1.1
• ссылки автора и кнопка исходного кода теперь встроены в плагин без фоновой загрузки из сети
• мелкие технические улучшения
