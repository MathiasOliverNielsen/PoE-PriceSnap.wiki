# Manifest
manifest = {
    name: "PoE PriceSnap",
    version: "0.1",
    description: "Screenshot → OCR → Autofill PoE Trade",
    permissions: ["activeTab", "scripting", "storage"],
    background: "background.js",
    content_scripts: ["content.js"],
    action: "popup.html"
}

# Background Script
onHotkeyPress(hotkey):
    captureScreenshot()
    openPopupUI()

# Popup Logic
onPopupLoad():
    displayButton("Upload Screenshot")
    displayButton("Search Trade")
    displayEmptyModList()

onUploadScreenshot(image):
    parsedData = OCR_Parse(image)
    displayParsedItem(parsedData)  // name, mods, tier highlights
    enableButton("Search Trade")

onSearchTrade():
    sendDataToContentScript(parsedData)
    contentScript.fillTradeSite(parsedData)

# OCR Logic
function OCR_Parse(image):
    text = Tesseract.read(image)
    parsedItem = parsePoEMods(text)  // Extract name, ilvl, mods
    for each mod in parsedItem.mods:
        mod.tier = determineTier(mod)  // T1, T2, T3
    return parsedItem

# Content Script
function fillTradeSite(parsedItem):
    openPoETradeSite()
    for each mod in parsedItem.mods:
        mapModToTradeFilter(mod)
    submitTradeSearch()

# Data Flow
1. User presses hotkey → background captures screenshot
2. Popup shows image + parses via OCR
3. Popup displays mods with tier highlights
4. User clicks "Search Trade" → content script fills trade site
