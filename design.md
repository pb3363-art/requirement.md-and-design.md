# Design Document

## Design Philosophy

READAPT is built on four core principles that guide every architectural decision:

**Accessibility-first, adaptive-by-default**: The system assumes users need personalized reading experiences and makes adaptation the primary interaction model, not an afterthought. Default configurations are carefully chosen to be broadly helpful while the system learns user preferences.

**Presets for speed, customization for control**: Users get immediate value through intelligent presets derived from assessment, but retain granular control through fine-tuned adjustments. This balances quick onboarding with long-term personalization needs.

**ML used as an assistive signal, not an opaque authority**: Machine learning provides recommendations and starting points, but users maintain agency over their reading experience. Model outputs are interpretable and users can override any automated decision.

**Privacy-preserving and client-heavy where possible**: Sensitive processing happens locally when feasible, with minimal data transmission. The system prioritizes user privacy over operational convenience.

## High-Level System Architecture

The READAPT platform employs a distributed architecture with four loosely coupled components:

```mermaid
graph TB
    subgraph "Client Browser"
        FE[Next.js Frontend]
        EXT[Chrome Extension]
    end
    
    subgraph "Backend Services"
        API[FastAPI Server]
        ML[ML Pipeline]
    end
    
    FE -->|Assessment Data| API
    API -->|Predictions| FE
    FE -->|Settings| EXT
    EXT -->|Applied Settings| FE
    API -->|OCR/Gaze Analysis| ML
    ML -->|Model Outputs| API
```

**Data Flow Architecture:**
1. **Assessment Phase**: Frontend collects quiz responses and optional gaze data, sends to backend for ML processing
2. **Prediction Phase**: Backend processes inputs through ML pipeline, returns personalized reading configurations
3. **Application Phase**: Frontend applies settings locally and synchronizes with browser extension
4. **Cross-Site Phase**: Extension applies consistent settings across arbitrary web content

**Component Contracts:**
- Frontend ↔ Backend: RESTful API with JSON payloads, stateless interactions
- Frontend ↔ Extension: Chrome messaging API with settings synchronization
- Backend ↔ ML: Internal function calls with structured data objects
- All components maintain clear separation of concerns with minimal shared state

## Frontend Design

### App Router Structure

The Next.js application uses App Router for clean page organization:

```
/app
├── page.tsx              # Landing and mode selection
├── dyslexia/
│   ├── quiz/page.tsx     # Dyslexia assessment flow
│   └── reader/page.tsx   # Dyslexia reading interface
├── adhd/
│   ├── assessment/page.tsx # Combined quiz + gaze capture
│   └── reader/page.tsx   # ADHD reading interface
└── low-vision/
    └── reader/page.tsx   # Low vision reading interface
```

### Mode-Based UX Design

Each condition receives a tailored user experience:

**Dyslexia Mode**: Emphasizes typography and spacing controls with quiz-driven font selection, line spacing optimization, and color contrast adjustment based on phonological processing patterns.

**ADHD Mode**: Focuses on attention management with reading cadence controls, distraction reduction overlays, and gaze-pattern feedback integration.

**Low Vision Mode**: Prioritizes visual clarity with high-contrast themes, magnification controls, and optimized color schemes for various vision conditions.

### Preset Interpolation Strategy

The system uses fractional interpolation between discrete presets to provide smooth adjustment experiences:

```typescript
interface ReadingPreset {
  fontSize: number;      // 12-24px in 0.5px increments
  lineHeight: number;    // 1.2-2.0 in 0.1 increments  
  letterSpacing: number; // 0-3px in 0.25px increments
  contrast: number;      // 0.7-1.0 in 0.05 increments
}
```

Fractional steps matter because reading comfort exists on a continuum. Users often need settings between standard presets, and fine-grained control enables precise optimization for individual visual processing differences.

### Custom Builder with Local Intent Classification

The natural language adjustment interface uses client-side intent classification to avoid sending user preferences to external services:

```typescript
const intentClassifier = {
  "make text bigger": { fontSize: +2 },
  "reduce spacing": { lineHeight: -0.2 },
  "darker background": { contrast: +0.1 }
};
```

Local classification protects privacy while providing immediate responsiveness. The system expands this dictionary based on common user requests without requiring server round-trips.

### Monitoring Agent Logic

The adaptation monitor tracks reading behavior through non-intrusive signals:

- **Scroll velocity patterns**: Unusually slow or fast scrolling may indicate reading difficulty
- **Pause duration analysis**: Extended pauses might suggest comprehension challenges
- **Return-to-text frequency**: Frequent re-reading could indicate suboptimal settings

**UX Safeguards**: The monitor suggests adjustments rather than making automatic changes, respects user dismissal of suggestions, and includes clear opt-out mechanisms to prevent notification fatigue.

### Gated Optional Features

Text-to-Speech and TL;DR summarization are intentionally gated behind user activation to avoid overwhelming the interface. These features appear as progressive disclosure elements that users can enable when needed, maintaining focus on core reading optimization.

## Backend Design

### FastAPI Endpoint Structure

The backend maintains clear separation of responsibilities across focused endpoints:

```python
# Assessment endpoints
POST /api/dyslexia/assess    # Quiz-based dyslexia prediction
POST /api/adhd/assess        # Combined quiz + gaze analysis
POST /api/ocr/extract        # Image-to-text conversion

# Utility endpoints  
GET /api/health              # System status
POST /api/settings/validate  # Configuration validation
```

### Stateless Design Philosophy

The backend operates as a pure function processor with minimal in-memory state:

- **No user sessions**: Each request contains complete context
- **No persistent connections**: Standard HTTP request-response cycle
- **Minimal caching**: Only for expensive ML model loading
- **Explicit cleanup**: Temporary files and memory cleared after each request

This design ensures horizontal scalability and eliminates session management complexity while maintaining fast response times through strategic caching of model artifacts.

### OCR Pipeline Integration

The OCR system uses Tesseract with preprocessing optimization:

```python
def process_image_ocr(image_data: bytes) -> str:
    # Preprocessing: contrast enhancement, noise reduction
    processed_image = enhance_image_for_ocr(image_data)
    
    # OCR extraction with confidence scoring
    text_result = tesseract.image_to_string(processed_image)
    
    # Post-processing: spell check, formatting cleanup
    return clean_extracted_text(text_result)
```

### ADHD Diagnosis Pipeline Flow

The ADHD assessment pipeline processes video input through multiple stages:

1. **Video Ingestion**: Accept webcam video in standard formats (WebM, MP4)
2. **Gaze Estimation**: Extract gaze coordinates using pre-trained ResNet-18 model
3. **Variability Analysis**: Calculate attention metrics from gaze pattern data
4. **Fusion Logic**: Combine gaze metrics with quiz-based severity assessment
5. **Recommendation Generation**: Output personalized reading configurations

**Resource Management**: Video files are processed in streaming fashion and immediately deleted after gaze extraction. Memory usage is bounded through frame-by-frame processing rather than loading entire videos.

## Machine Learning Design Decisions

### Dyslexia Model Design

**Model Choice Rationale**: RandomForest classifier provides the optimal balance of interpretability, training speed, and accuracy for hackathon constraints. The model avoids deep learning complexity while delivering reliable predictions from limited training data.

**Feature Engineering**: 
- Quiz response patterns mapped to phonological processing indicators
- Response timing analysis for cognitive load assessment  
- Confidence scoring based on response consistency
- Demographic factors when provided (age, reading experience)

**Training Pipeline**: Standard scikit-learn workflow with cross-validation, feature scaling, and hyperparameter tuning. The model size remains under 10MB for fast loading and client-side deployment potential.

### ADHD Gaze Analysis Design

**Gaze as Sensor Philosophy**: Rather than attempting clinical ADHD diagnosis, the system treats gaze estimation as a behavioral sensor that indicates attention patterns relevant to reading optimization.

**Pre-trained Model Justification**: Gaze360 ResNet-18 provides robust gaze estimation without requiring custom training data. The model generalizes well across different users and camera setups, crucial for hackathon demonstration reliability.

**Variability Metric Design**:
```python
def calculate_attention_variability(gaze_points: List[Point]) -> float:
    # Measure gaze dispersion over time windows
    window_dispersions = []
    for window in sliding_windows(gaze_points, window_size=30):
        dispersion = calculate_spatial_variance(window)
        window_dispersions.append(dispersion)
    
    # Higher variability suggests attention challenges
    return np.std(window_dispersions)
```

**Fusion Strategy**: Gaze variability scores combine with quiz-based severity ratings through weighted averaging, with quiz responses receiving higher weight due to self-reported accuracy.

### Ethical ML Design

**Non-Diagnostic Intent**: The system explicitly avoids medical diagnosis claims. All outputs are framed as "reading optimization suggestions" rather than condition assessments. Model confidence scores are exposed to users, and recommendations include uncertainty indicators.

**Bias Mitigation**: Training data includes diverse demographic representation, and model performance is monitored across different user groups. Feature selection avoids protected characteristics while maintaining prediction accuracy.

## Browser Extension Design

### Manifest V3 Constraints and Adaptations

Chrome's Manifest V3 architecture imposes significant constraints that shape the extension design:

**Service Worker Limitations**: Background scripts can be terminated unpredictably, requiring persistent storage of all critical state and robust restart handling.

**Content Security Policy**: Inline script restrictions necessitate careful separation of content modification logic from page scripts.

**Host Permissions**: Dynamic permission requests enable users to control which sites receive reading modifications.

### Overlay vs Inline Strategy

The extension employs a hybrid approach based on content analysis:

**Overlay Mode**: Used for complex layouts where inline modification might break functionality. Creates a reading-optimized layer above original content with user-controlled transparency.

**Inline Mode**: Directly modifies DOM elements for simple text content, providing seamless integration with existing page functionality.

**Selection Logic**: Automatic detection based on page complexity, with manual override options for user preference.

### Readability Guardrails

The extension implements safety mechanisms to prevent accessibility degradation:

- **Contrast validation**: Ensures modified color schemes meet WCAG AA standards
- **Font size bounds**: Prevents text from becoming unreadably small or large
- **Layout preservation**: Maintains essential page functionality (navigation, forms)
- **Revert mechanisms**: One-click restoration of original page appearance

### Message Passing Architecture

Communication between web app and extension uses Chrome's messaging API with structured protocols:

```typescript
interface SettingsMessage {
  type: 'APPLY_SETTINGS';
  settings: ReadingPreset;
  mode: 'dyslexia' | 'adhd' | 'low-vision';
}

interface StatusMessage {
  type: 'SETTINGS_APPLIED';
  success: boolean;
  appliedElements: number;
}
```

### Service Worker Resilience

The extension handles service worker invalidation through:

- **State persistence**: All settings stored in chrome.storage.local
- **Lazy reinitialization**: Content scripts detect worker unavailability and trigger restart
- **Graceful degradation**: Core functionality continues even during worker transitions

## Data Privacy and Ethics

### Privacy-Preserving Architecture

**No Raw Video Storage**: Webcam video is processed in real-time for gaze extraction, with only coordinate data retained. Original video files are immediately deleted after processing.

**Minimal Data Transmission**: Only essential parameters are sent to backend services. User preferences and reading content remain client-side when possible.

**Local-First Processing**: Intent classification, preset interpolation, and basic text processing occur entirely in the browser to minimize data exposure.

### Transparency and User Control

**Explainable Outputs**: ML model predictions include confidence scores and feature importance rankings that users can review.

**Granular Permissions**: Users control which data types (quiz responses, gaze data, reading content) are shared with backend services.

**Data Deletion**: Clear mechanisms for users to remove all stored data, with confirmation of deletion completion.

## Scalability and Extensibility

### Modular ML Architecture

The system uses ONNX model serialization to enable easy model swapping:

```python
class ModelRegistry:
    def load_model(self, model_type: str, version: str) -> ONNXModel:
        model_path = f"models/{model_type}/{version}.onnx"
        return onnx.load(model_path)
```

This architecture supports A/B testing of different models and gradual rollout of improvements without code changes.

### Extension Points for Future Enhancement

**Better Gaze Backbones**: The gaze estimation pipeline can incorporate more sophisticated models (MediaPipe, custom-trained networks) without changing the variability analysis logic.

**Multilingual OCR**: Additional language models can be added to the OCR pipeline through configuration rather than code modification.

**Advanced Reading Metrics**: New behavioral signals (eye tracking, reading speed, comprehension assessment) can be integrated through the existing monitoring agent framework.

### Deployment Flexibility

The loosely coupled architecture supports various deployment strategies:
- **Monolithic**: All components on single server for development
- **Microservices**: Independent scaling of ML and API components  
- **Edge Computing**: Client-side model deployment for reduced latency
- **Hybrid**: Critical path local, advanced features cloud-based

## Trade-offs and Limitations

### Accuracy vs Feasibility

**Model Simplicity**: RandomForest and basic gaze analysis sacrifice some accuracy for interpretability and fast training. More sophisticated models would require extensive training data and computational resources beyond hackathon scope.

**Assessment Duration**: Gaze analysis requires 30-60 seconds of video for reliable metrics, creating friction in the user experience. Shorter assessments would reduce accuracy significantly.

### Real-Time Constraints

**Browser Performance**: DOM manipulation for reading modifications can impact page performance on complex sites. The system prioritizes essential modifications over comprehensive styling.

**Network Latency**: Backend ML processing introduces 200-500ms delays for initial assessments. Caching and local processing mitigate this for subsequent interactions.

### Hackathon Scope Decisions

**Limited Training Data**: Models are trained on synthetic and limited real-world data, affecting generalization to diverse user populations.

**Platform Constraints**: Chrome-only extension support limits accessibility for users on other browsers.

**Feature Completeness**: Advanced features like collaborative reading, progress tracking, and detailed analytics are deferred to focus on core functionality.

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

<function_calls>
<invoke name="prework">
<parameter name="featureName">readapt-platform

Based on the prework analysis, the following properties validate the system's correctness across all testable requirements:

**Property 1: Mode Selection Consistency**
*For any* condition mode selection (Dyslexia, ADHD, Low Vision), the system should present the appropriate assessment flow specific to that condition
**Validates: Requirements 1.2**

**Property 2: Text Input Processing**
*For any* valid text input (paste or OCR), the system should successfully process and make it available for reading optimization
**Validates: Requirements 1.3, 2.2**

**Property 3: Settings Application Performance**
*For any* valid reading configuration and text content, applying the settings should complete within 200ms and correctly modify typography, spacing, contrast, and cadence according to the configuration
**Validates: Requirements 1.4, 5.1**

**Property 4: Preset System Granularity**
*For any* visual parameter in the preset system, adjustments should be available in the specified fine-grained increments (0.5px for font size, 0.1 for line height, etc.)
**Validates: Requirements 1.5**

**Property 5: Natural Language Interface**
*For any* valid natural language adjustment request, the system should correctly interpret the intent and apply the corresponding setting modifications
**Validates: Requirements 1.7**

**Property 6: Inactivity Monitoring**
*For any* period of user inactivity exceeding the threshold, the Adaptation Monitor should detect the inactivity and suggest appropriate reading adjustments
**Validates: Requirements 1.8**

**Property 7: ML Assessment Consistency**
*For any* valid quiz response pattern, the Assessment Engine should produce consistent, valid dyslexia-specific reading settings
**Validates: Requirements 2.1**

**Property 8: Gaze Analysis Processing**
*For any* valid webcam video input, the Assessment Engine should extract gaze patterns and calculate meaningful attention variability metrics
**Validates: Requirements 2.3, 3.3**

**Property 9: Assessment Fusion Logic**
*For any* combination of valid quiz responses and gaze analysis data, the system should generate unified reading recommendations that incorporate both signal types
**Validates: Requirements 2.4**

**Property 10: API Response Performance**
*For any* valid API request to prediction endpoints, the system should respond within 500ms with properly formatted results
**Validates: Requirements 2.6**

**Property 11: Non-Diagnostic Output Compliance**
*For any* Assessment Engine output, the results should not contain clinical diagnostic language or medical claims about ADHD or other conditions
**Validates: Requirements 3.4**

**Property 12: Extension Cross-Site Functionality**
*For any* website with standard HTML structure, the Extension Agent should successfully apply reading settings without breaking core site functionality
**Validates: Requirements 4.1**

**Property 13: Extension Readability Guardrails**
*For any* high-contrast or custom visual modification, the Extension Agent should maintain content readability and prevent accessibility degradation
**Validates: Requirements 4.3**

**Property 14: Settings Persistence Reliability**
*For any* applied user settings, the Extension Agent should maintain those settings across page reloads, navigation, and service worker restarts
**Validates: Requirements 4.4**

**Property 15: Dynamic Content Adaptation**
*For any* dynamically changing website content, the Extension Agent should detect changes and reapply reading settings to new elements
**Validates: Requirements 4.5**

**Property 16: Error Handling Clarity**
*For any* system error condition, the Reading System should provide clear, actionable error messages and recovery options to users
**Validates: Requirements 5.5**

**Property 17: Video Data Cleanup**
*For any* webcam video processed for gaze analysis, the system should completely remove the video data from storage after processing completion
**Validates: Requirements 6.1**

**Property 18: Minimal Data Transmission**
*For any* user data transmission, the system should include only necessary information in payloads and exclude extraneous data
**Validates: Requirements 6.2**

**Property 19: Data Deletion Completeness**
*For any* user data deletion request, the system should remove all associated personal information and confirm successful deletion
**Validates: Requirements 6.5**

**Property 20: Keyboard Navigation Completeness**
*For any* interface element in the Reading System, users should be able to access and operate it using only keyboard navigation
**Validates: Requirements 7.1**

**Property 21: Screen Reader Accessibility**
*For any* screen reader detection scenario, the Reading System should provide appropriate ARIA labels and semantic markup for all interactive elements
**Validates: Requirements 7.3**

**Property 22: Configuration Consistency**
*For any* user configuration combination, the Reading System should maintain consistent interface behavior and visual presentation
**Validates: Requirements 7.4**

## Error Handling

The system implements comprehensive error handling across all components:

**Frontend Error Boundaries**: React error boundaries catch component failures and provide graceful degradation with user-friendly error messages and recovery options.

**Backend Exception Handling**: FastAPI exception handlers provide structured error responses with appropriate HTTP status codes and actionable error descriptions.

**ML Pipeline Resilience**: Model prediction failures trigger fallback to default configurations, ensuring users always receive usable reading settings.

**Extension Error Recovery**: Chrome extension errors are logged locally and trigger automatic retry mechanisms with progressive fallback to basic functionality.

## Testing Strategy

READAPT employs a dual testing approach combining unit tests for specific scenarios with property-based tests for comprehensive validation:

**Unit Testing Focus**:
- Specific user interaction flows (quiz completion, settings application)
- Integration points between components (API contracts, message passing)
- Edge cases and error conditions (network failures, invalid inputs)
- Accessibility compliance verification (keyboard navigation, screen reader compatibility)

**Property-Based Testing Configuration**:
- **Library**: Hypothesis for Python backend, fast-check for TypeScript frontend
- **Iterations**: Minimum 100 iterations per property test to ensure statistical confidence
- **Test Tagging**: Each property test references its design document property with format: **Feature: readapt-platform, Property {number}: {property_text}**

**Property Test Implementation**:
Each correctness property maps to a single property-based test that validates the universal behavior across randomized inputs. For example, Property 3 (Settings Application Performance) generates random reading configurations and text content to verify consistent performance and correctness.

**Coverage Strategy**:
- Unit tests validate concrete examples and integration scenarios
- Property tests verify universal correctness across input spaces
- Together, they provide comprehensive validation of both specific behaviors and general system properties

## Design Summary

READAPT represents a **technically grounded** approach to assistive reading technology that balances sophisticated ML capabilities with practical usability constraints. The architecture demonstrates clear separation of concerns, robust error handling, and privacy-preserving design principles.

The system is **ethically designed** with explicit non-diagnostic positioning, transparent ML outputs, and comprehensive user control over data and settings. Privacy protection through local processing and minimal data transmission reflects responsible AI development practices.

Most importantly, READAPT is **product-oriented rather than research-only**. The design prioritizes user experience, real-world deployment constraints, and measurable outcomes over theoretical sophistication. Every architectural decision serves the goal of delivering immediate value to users with reading accessibility needs while maintaining the flexibility for future enhancement and scaling.