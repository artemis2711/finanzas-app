# Graph Report - finanzas-app  (2026-12-12)

## Corpus Check
- 6 files · ~162,451 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 401 nodes · 1213 edges · 21 communities (18 shown, 3 thin omitted)
- Extraction: 97% EXTRACTED · 3% INFERRED · 0% AMBIGUOUS · INFERRED: 42 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Renderizado Principal y Vistas KPI
- Núcleo Core y Utilidades Base
- Organizador de Parrilla Drag-and-Drop
- Estado Local y Sincronización Clásica
- Autoregistro, Parsing y Duplicados
- Normalización, Borrado y Reconstrucción
- Recurrentes, Liquidez, Tours y Exportación
- Sincronización y Autenticación Supabase
- Navegación Móvil y Respaldo JSON
- Perfil de Uso, Compartidos y Préstamos
- Onboarding y Guías Interactivas
- Notificaciones de Facturación Capacitor
- Manifiesto PWA (manifest.json)
- Fechas Chile e Importación IA
- Ciclos de Tarjetas de Crédito
- Selector Unificado de Período
- Formateo en Vivo de Inputs CLP
- Helpers Seguros del DOM
- Acordeones de Configuración
- Service Worker y Caché PWA

## God Nodes (most connected - your core abstractions)
1. `escapeHtml()` - 44 edges
2. `initParrillaSubsectionsOrganizer()` - 37 edges
3. `formatCLP()` - 34 edges
4. `showToast()` - 32 edges
5. `renderAllViews()` - 30 edges
6. `runSupabaseSync()` - 28 edges
7. `renderSpecificTab()` - 22 edges
8. `initMultiDeviceSyncUI()` - 22 edges
9. `computeAggregates()` - 20 edges
10. `saveAllStateInstant()` - 19 edges

## Surprising Connections (you probably didn't know these)
- `bindAlphaEvents()` --indirect_call--> `openOnboardingModal()`  [INFERRED]
  graphify-out/_ast_tmp/index_script_2.js → graphify-out/_ast_tmp/index_script_1.js

## Import Cycles
- None detected.

## Communities (21 total, 3 thin omitted)

### Community 0 - "Renderizado Principal y Vistas KPI"
Cohesion: 0.07
Nodes (81): applyDistributionAndConfigToAllMonths(), applyPrivacyMaskUI(), autoBalanceSalaryDistributor(), buildAutoregSavingsOptionsHtml(), buildDailyBurnCurveSvg(), buildExpandablePersonalRowHtml(), buildGroupedBarChartSvg(), buildPeopleOptionsHtml() (+73 more)

### Community 1 - "Núcleo Core y Utilidades Base"
Cohesion: 0.04
Nodes (42): ACCIDENTAL_OLD_DETALLES_AS_SAV_CATS, applyUiTextsToDom(), _backendDeleteQueue, BASIC_ALLOWED_TABS, CHILE_NOW, classifyIncomeMovForAgg(), compareByFechaDesc(), DEFAULT_MOBILE_DAILY_TABS (+34 more)

### Community 2 - "Organizador de Parrilla Drag-and-Drop"
Cohesion: 0.16
Nodes (35): initParrillaSubsectionsOrganizer(), agrega(), aplica(), buildWidgetPreviewHtml(), celda(), compacta(), creaWidget(), dentroDe() (+27 more)

### Community 3 - "Estado Local y Sincronización Clásica"
Cohesion: 0.17
Nodes (29): applyDefaultCardToManualForm(), applyRemoteSyncResponse(), buildSyncVisualDigest(), callAppsScriptSyncApi(), detectCrossDeviceDuplicates(), flushLocalStorageStateNow(), getAllowedDupPairsMap(), getOrCreateSyncDeviceId() (+21 more)

### Community 4 - "Autoregistro, Parsing y Duplicados"
Cohesion: 0.11
Nodes (22): addMonthsYMD(), buildDupReasonText(), checkInstallmentSeriesInHistory(), computeCycleClient(), diffDaysYMD(), executeApprovedImportBatch(), findSameAmountRecommendation(), findSmartDuplicate() (+14 more)

### Community 5 - "Normalización, Borrado y Reconstrucción"
Cohesion: 0.15
Nodes (23): applyRemoteAppStateConfig(), applySubsectionsLayout(), buildCrossDeviceStatePayload(), computeMovementsDeltaFromSeed(), computeStatePayloadFingerprint(), deleteMovementsFromBackendReliable(), extractNumericId(), getMovementSignature() (+15 more)

### Community 6 - "Recurrentes, Liquidez, Tours y Exportación"
Cohesion: 0.16
Nodes (19): applySavedFloatingHelpPosition(), bindDraggableFloatingHelpButton(), bindExtraAlphaEvents(), closeSectionTour(), computeRealBalanceForAccount(), exportHistoryToCsv(), exportHistoryToExcel(), getExportRows() (+11 more)

### Community 7 - "Sincronización y Autenticación Supabase"
Cohesion: 0.25
Nodes (22): bindSupabaseEvents(), ensureValidSbSession(), fetchAllUserMovementsPaged(), getSbMeta(), getSbSession(), handlePostAuthFirstSync(), pushChunksToSupabase(), pushConfigBlocksToSupabase() (+14 more)

### Community 8 - "Navegación Móvil y Respaldo JSON"
Cohesion: 0.15
Nodes (14): closeEditModal(), closeInstallmentConfirmModal(), closeMobileDrawer(), closeParrillaModal(), exportLocalBackupJson(), getMobileDailyTabs(), getOrderedMobileBottomTabs(), importLocalBackupJson() (+6 more)

### Community 9 - "Perfil de Uso, Compartidos y Préstamos"
Cohesion: 0.30
Nodes (13): applyAppProfileToUI(), applySmartOnbDefaults(), bindAlphaEvents(), ensureCreditosTabInConfig(), getRealHouseholdPeople(), getSharedConfig(), isCategoryCommon(), loadAlphaState() (+5 more)

### Community 10 - "Onboarding y Guías Interactivas"
Cohesion: 0.26
Nodes (14): finishOnboardingModal(), getActiveOnboardingSteps(), getDefaultAlphaProfile(), getDismissedTipsMap(), initOnboardingAndGuides(), isDrilldownGuideDismissed(), openOnboardingModal(), renderOnbFinalSummary() (+6 more)

### Community 11 - "Notificaciones de Facturación Capacitor"
Cohesion: 0.45
Nodes (11): cancelBillingNotificationForCard(), ensureNotifPermissionsAndActions(), getCapacitorLocalNotifications(), getCardNotifStateMap(), getNextBillingDateForDay(), handleBillingNotificationAction(), hashStringToNotifId(), initNewFeaturesSuite() (+3 more)

### Community 12 - "Manifiesto PWA (manifest.json)"
Cohesion: 0.20
Nodes (9): background_color, description, display, icons, name, orientation, short_name, start_url (+1 more)

### Community 13 - "Fechas Chile e Importación IA"
Cohesion: 0.22
Nodes (9): getChileDateAndMonth(), getDefaultCycleForCardAndMonth(), getYearsWithData(), isAiImportEnabled(), normalizeTenpoDateStr(), resetToCurrentChilePeriod(), syncActivePeriodLabelsAndResetBtn(), tryParseWithSupabaseAi() (+1 more)

### Community 14 - "Ciclos de Tarjetas de Crédito"
Cohesion: 0.47
Nodes (6): buildSingleCyclePanelHtml(), filterMovementsForCardCycle(), getPreviousCycleString(), parseCycleMonthIndices(), populateHistCycleFilterOptions(), renderCyclesTable()

### Community 15 - "Selector Unificado de Período"
Cohesion: 0.40
Nodes (5): handleCatPeriodChange(), handleGlobalPeriodChange(), handleSavPeriodChange(), onHomePeriodChange(), setActivePeriodUnified()

### Community 16 - "Formateo en Vivo de Inputs CLP"
Cohesion: 0.70
Nodes (3): attachClpFormatter(), formatClpDisplay(), stripClpRaw()

### Community 17 - "Helpers Seguros del DOM"
Cohesion: 0.50
Nodes (4): safeGetEl(), safeSetChecked(), safeSetClass(), safeSetHtml()

## Knowledge Gaps
- **3 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `initParrillaSubsectionsOrganizer()` connect `Organizador de Parrilla Drag-and-Drop` to `Núcleo Core y Utilidades Base`?**
  _High betweenness centrality (0.128) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `initParrillaSubsectionsOrganizer()` (e.g. with `guarda()` and `restaura()`) actually correct?**
  _`initParrillaSubsectionsOrganizer()` has 2 INFERRED edges - model-reasoned connections that need verification._
- **Should `Renderizado Principal y Vistas KPI` be split into smaller, more focused modules?**
  _Cohesion score 0.06925624811803674 - nodes in this community are weakly interconnected._
- **Why does `openOnboardingModal()` connect `Onboarding y Guías Interactivas` to `Núcleo Core y Utilidades Base`, `Perfil de Uso, Compartidos y Préstamos`?**
  _High betweenness centrality (0.064) - this node is a cross-community bridge._
- **Should `Núcleo Core y Utilidades Base` be split into smaller, more focused modules?**
  _Cohesion score 0.03996983408748114 - nodes in this community are weakly interconnected._
- **Why does `bindAlphaEvents()` connect `Perfil de Uso, Compartidos y Préstamos` to `Onboarding y Guías Interactivas`?**
  _High betweenness centrality (0.060) - this node is a cross-community bridge._
- **Should `Autoregistro, Parsing y Duplicados` be split into smaller, more focused modules?**
  _Cohesion score 0.10582010582010581 - nodes in this community are weakly interconnected._