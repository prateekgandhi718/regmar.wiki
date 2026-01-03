flowchart TD
  addAccount[AddAccount] --> fetchSamples
  fetchSamples --> geminiPrompt
  geminiPrompt --> parserConfig[SaveSingleParserConfig]
  parserConfig --> syncLoop[SyncNewEmails]
  syncLoop --> classifyEmail{Classifier: Transaction?}
  classifyEmail -- No --> skip
  classifyEmail -- Yes --> extractAmount
  extractAmount -- NotFound --> skip
  extractAmount -- Found --> extractDesc
  extractDesc --> setType
  setType --> saveTxn[SaveTransaction]