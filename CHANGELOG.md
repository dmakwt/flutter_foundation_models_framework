## 0.2.2

### 🐛 Bug Fixes
- **Fixed Xcode 27 build failure** ("switch must be exhaustive") in the iOS and macOS plugins. The Xcode 27 SDK adds new cases to the non-frozen Foundation Models enums `Transcript.Entry` (`.reasoning`) and `Transcript.Segment` (`.attachment`, `.custom`), which broke the exhaustive `switch` statements in `serializeSegment` and `mapTranscriptEntries`.
- Added `@unknown default` clauses to all `switch` statements over non-frozen Apple framework enums (`Transcript.Entry`, `Transcript.Segment`, and `LanguageModelSession.GenerationError`) so the plugin keeps compiling as Apple adds enum cases in future SDKs.

### ✨ Improvements
- **First-class handling of reasoning transcripts on Xcode 27+.** When built with a Swift 6.4+ toolchain (Xcode 27+), `.reasoning` transcript entries are serialized with a dedicated `reasoning` role and their segments are mapped just like other entries, and `.attachment`/`.custom` segments are serialized explicitly. This is gated behind `#if compiler(>=6.4)` so the plugin continues to build on Xcode 26 (where those cases do not exist), falling back to the `@unknown default` behavior there.

## 0.2.1

### 📚 Documentation Improvements
- Added comprehensive **Apple Intelligence enablement guide** for macOS users
- Included visual setup instructions with screenshots for System Settings
- Enhanced README with clear macOS configuration requirements
- Added troubleshooting section for Apple Intelligence availability issues

### 🐛 Bug Fixes
- Improved error messaging for Apple Intelligence unavailability
- Better handling of language/region settings that may prevent Apple Intelligence access
- Enhanced availability check to provide more actionable feedback

### 🛠 Platform Updates
- Verified compatibility with macOS 26.1
- Confirmed M1/M2/M3 chip support with Apple Intelligence
- Updated example app with better status reporting

### ⚠️ Important Notes
- **macOS users must enable Apple Intelligence** in System Settings → Apple Intelligence & Siri
- Language must be set to English (United States) for Apple Intelligence to function
- On-device models must finish downloading before the framework becomes available

## 0.2.0

**MAJOR UPDATE**: Complete implementation overhaul with proper Apple Foundation Models API compliance, cross-platform support, streaming capabilities, and enhanced features.

### 🎉 New Features
- **Streaming Support**: Real-time token streaming with delta updates and cancellation support
- **macOS Support**: Full macOS 15.0+ platform support alongside iOS 26.0+
- **Persistent Sessions**: Proper session lifecycle management with transcript history
- **Generation Options**: Control temperature, token limits, and sampling strategies
- **Guardrail Levels**: Configure content safety (strict/standard/permissive)
- **Session Instructions**: Provide system-level instructions for behavior guidance
- **Rich Responses**: Access raw content, transcript entries, and structured metadata
- **Session Pre-warming**: Reduce first-token latency with `prewarm()` method
- **Resource Management**: Proper session disposal with `dispose()` method

### 🔧 API Improvements
- **Session Management**: Sessions now persist across multiple interactions
- **Error Handling**: Structured error codes and sanitized error messages
- **Security**: Built-in prompt validation and injection protection
- **Performance**: Session reuse instead of recreation per request
- **Type Safety**: Enhanced Pigeon schema with new data classes

### 🐛 Bug Fixes
- Fixed incorrect `LanguageModelSession()` instantiation
- Updated availability enum to match Apple's final API
- Corrected response method signatures
- Fixed session lifecycle issues causing performance degradation
- Resolved memory management concerns

### 🛠 Technical Changes
- Implemented native streaming with EventChannel for real-time token delivery
- Unified iOS/macOS implementation with platform conditionals
- Added `SessionManager` for proper resource management
- Implemented `SecurityManager` for prompt validation
- Updated to use correct `SystemLanguageModel.Availability.UnavailableReason` enum
- Added proper generation options mapping
- Implemented transcript entry serialization with segments
- Thread-safe streaming with proper task cancellation and cleanup

### 📱 Platform Updates
- iOS: 26.0+ (unchanged)
- macOS: 15.0+ (new)
- Both platforms use unified Swift implementation

### 📚 Documentation
- Updated README with new API features
- Added generation options examples
- Documented guardrail levels
- Enhanced API reference with all new methods
- Added cross-platform setup instructions

### ⚠️ Known Limitations
- Structured generation (`@Generable`) not yet supported
- Tool/function calling not available
- Requires physical device with Apple Intelligence enabled
- iOS version numbers are placeholders pending Apple's final release

## 0.1.0

**BREAKING CHANGES**: Complete API redesign to focus on session-based Foundation Models framework.

### 🔄 API Changes
- **REMOVED**: Text summarization and embedding features
- **NEW**: Session-based language model interaction using `LanguageModelSession`
- **NEW**: Prompt-response interface with `respond()` method
- **NEW**: Convenience `sendPrompt()` method for single interactions

### ✨ New Features
- **Language Model Sessions**: Create persistent sessions for multi-turn conversations
- **Session Management**: Easy session creation via `FoundationModelsFramework.createSession()`
- **Mock Implementation**: Full mock support for development and testing
- **Enhanced Error Handling**: Graceful error handling with detailed error messages

### 🛠 Technical Changes
- Updated Pigeon API definition to use `ChatRequest` and `ChatResponse`
- Simplified Swift implementation using `LanguageModelSession()` directly
- Improved availability checking for iOS 26.0+ and Apple Intelligence
- Updated example app with modern chat interface
- Comprehensive test coverage for new API

### 📱 Example App
- Beautiful chat-like interface
- Session management demonstration
- Real-time prompt-response interactions
- Error handling and availability checking

### 📚 Documentation
- Complete README update with new usage examples
- Session-based conversation patterns
- Mock testing guidelines
- Updated API reference

## 0.0.1

Initial release of Foundation Models Framework for Flutter.

### Features
- **Text Summarization**: Generate concise summaries using Apple's Foundation Models
- **Text Embeddings**: Create vector representations for semantic analysis
- **Device Availability Check**: Verify Foundation Models support on iOS devices
- **Type-safe API**: Built with Pigeon for reliable platform communication
- **iOS 26.0+ Support**: Full integration with Apple's Foundation Models framework

### Platform Support
- iOS 26.0 or later
- Flutter 3.0.0 or later

### Documentation
- Comprehensive README with installation and usage instructions
- Complete example application demonstrating all features
- API reference and error handling guidelines

### Technical Implementation
- Pigeon-generated platform channels for type-safe communication
- Swift implementation using Foundation Models framework
- Singleton pattern for easy access to functionality
- Proper error handling and device compatibility checks
