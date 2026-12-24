# Предлагаемая модель данных

## Сущности
- AdminUser: id, email, passwordHash/authProvider, role, active, createdAt.
- Session: adminUserId, expiry, revokedAt (если управляется собственной сессией).
- Page: slug, title, body, seoTitle, seoDescription, publishedAt.
- MediaAsset: id, storageKey, alt, copyrightStatus, usageConsent, createdAt.
- Package: id, slug, name, description, active, sortOrder, priceFrom?.
- Addon: id, name, priceRule, priceValue, active.
- PricingRule: id, version, effectiveFrom, configJson, active.
- AvailabilityBlock: id, startsAt, endsAt, reason, createdBy; календарь внутренних ограничений, не обещание реального наличия места.
- BookingRequest: id, publicReference, parentName, phone, email?, requestedStart, requestedDuration?, guestCount?, packageId?, quoteSnapshotJson, customerNote?, status, createdAt, updatedAt.
- ConsentRecord: id, bookingRequestId, consentType, documentVersion, acceptedAt, source.
- BookingStatusHistory: id, bookingRequestId, oldStatus, newStatus, actorId, reason?, createdAt.
- AuditLog: id, actorId, action, entityType, entityId, createdAt; минимизация ПДн в журнале.
- NotificationOutbox: id, eventType, entityId, status, attempts, lastError?, nextAttemptAt.
- BusinessSettings: key, value, updatedBy, updatedAt.

## Инварианты
- Цена заявки фиксируется в quoteSnapshotJson, чтобы будущие изменения цен не переписывали историческую оценку.
- Справочник пакетов и услуг версионируется; не стирать историю заявок.
- Удаление персональных данных проектируется с учётом сроков хранения и законных оснований.
- В БД хранятся только необходимые данные; никаких ФИО и дат рождения детей по умолчанию.
- PublicReference не должен быть предсказуемым секретом, дающим доступ к персональным данным.
- Административные изменения и подтверждение заявок требуют аутентификации.

## Будущие сущности (не MVP)
CustomerAccount, LoyaltyBalance, Payment, Refund, CalendarSlot, EventReservation, IntegrationSyncLog. Включать после утверждения бизнес-процессов.
