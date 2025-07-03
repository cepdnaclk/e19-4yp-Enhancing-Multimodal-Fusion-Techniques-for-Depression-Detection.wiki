<html><head></head><body><h1>Enhancing Multimodal Fusion Techniques for Depression Detection</h1>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#overview">Overview</a></li>
<li><a href="https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#key-features">Key Features</a></li>
<li><a href="https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#system-architecture">System Architecture</a></li>
<li><a href="https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#technology-stack">Technology Stack</a></li>
<li><a href="https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#project-components">Project Components</a></li>
<li><a href="https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#data-processing-pipeline">Data Processing Pipeline</a></li>
<li><a href="https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#web-application">Web Application</a></li>
<li><a href="https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#installation-guide">Installation Guide</a></li>
<li><a href="https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#usage-instructions">Usage Instructions</a></li>
<li><a href="https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#api-documentation">API Documentation</a></li>
<li><a href="https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#research-team">Research Team</a></li>
<li><a href="https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#contributing">Contributing</a></li>
<li><a href="https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#license">License</a></li>
</ul>
<h2>Overview</h2>
<p>This project presents an innovative approach to depression detection through advanced multimodal fusion techniques. By combining audio, video, text, and clinical data, our system provides comprehensive mental health assessment capabilities with robust handling of real-world data challenges.</p>
<h3>Research Objectives</h3>
<ul>
<li>Develop resilient multimodal fusion methods for depression detection</li>
<li>Address critical challenges in missing modalities and class imbalance</li>
<li>Integrate clinical data to enhance detection accuracy</li>
<li>Create a user-friendly platform connecting patients with mental health professionals</li>
<li>Provide accessible depression screening through intelligent chatbot interactions</li>
</ul>
<h2>Key Features</h2>
<h3>🔧 Technical Innovations</h3>
<ul>
<li><strong>Missing Modality Handling</strong>: Advanced techniques to maintain performance when data is incomplete</li>
<li><strong>Class Imbalance Resolution</strong>: Sophisticated balancing methods to prevent overfitting</li>
<li><strong>Clinical Data Integration</strong>: Automated extraction of clinically relevant information from transcripts</li>
<li><strong>Multimodal Fusion</strong>: State-of-the-art fusion techniques combining multiple data types</li>
</ul>
<h3>💻 Platform Features</h3>
<ul>
<li><strong>Counselor Channeling</strong>: Professional mental health practitioner matching system</li>
<li><strong>Interactive Chatbot</strong>: AI-powered depression screening questionnaire</li>
<li><strong>Real-time Communication</strong>: WebSocket-based counselor-patient communication</li>
<li><strong>Secure Data Handling</strong>: HIPAA-compliant data processing and storage</li>
<li><strong>Cloud Scalability</strong>: AWS-based infrastructure for reliable service delivery</li>
</ul>
<h2>System Architecture</h2>
<h3>High-Level Architecture</h3>
<pre><code>┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │    Backend      │    │  AI Processing  │
│   (React.js)    │◄──►│  (Spring Boot)  │◄──►│    (Python)     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                    ┌─────────────────┐
                    │  Cloud Storage  │
                    │     (AWS)       │
                    └─────────────────┘
</code></pre>
<h3>Component Breakdown</h3>
<h4>Frontend Layer (React.js)</h4>
<ul>
<li><strong>User Dashboard</strong>: Personal depression assessment history and trend visualization</li>
<li><strong>Counselor Portal</strong>: Comprehensive interface for mental health professionals</li>
<li><strong>Chatbot Interface</strong>: Interactive depression screening questionnaire system</li>
<li><strong>Real-time Communication</strong>: WebSocket integration for seamless counselor-patient interaction</li>
<li><strong>File Upload Components</strong>: Secure multimedia data upload functionality</li>
<li><strong>Authentication Module</strong>: Robust user login, registration, and session management</li>
</ul>
<h4>Backend Layer (Spring Boot)</h4>
<ul>
<li><strong>RESTful API Gateway</strong>: Centralized endpoint management for frontend communication</li>
<li><strong>Authentication Service</strong>: JWT-based secure user authentication and authorization</li>
<li><strong>User Management Service</strong>: Comprehensive user profiles, roles, and permissions system</li>
<li><strong>Counselor Matching Service</strong>: Intelligent algorithm-based counselor assignment</li>
<li><strong>Session Management</strong>: Advanced counseling session scheduling and tracking</li>
<li><strong>Data Processing Coordinator</strong>: Orchestration of AI model inference requests</li>
<li><strong>Notification Service</strong>: Multi-channel notifications (email/SMS) for appointments and results</li>
</ul>
<h4>AI Processing Layer (Python)</h4>
<ul>
<li><strong>Model Inference API</strong>: High-performance serving of trained depression detection models</li>
<li><strong>Multimodal Fusion Service</strong>: Advanced combination of audio, video, and text predictions</li>
<li><strong>Feature Extraction Services</strong>: Efficient processing of raw data into model-ready features</li>
<li><strong>Clinical Data Processor</strong>: Automated extraction of clinically relevant information</li>
</ul>
<h4>Cloud Infrastructure (AWS)</h4>
<ul>
<li><strong>S3 Storage</strong>: Scalable storage for raw and processed multimedia files</li>
<li><strong>Lambda Functions</strong>: Serverless data preprocessing triggers</li>
<li><strong>EC2 Instances</strong>: Compute resources for model training and inference</li>
<li><strong>RDS</strong>: Managed database services for application data</li>
</ul>
<h2>Technology Stack</h2>

Component | Technologies
-- | --
AI/ML Development | Python, PyTorch, NumPy, Pandas, Scikit-learn, OpenCV
Frontend | React.js, JavaScript, HTML5, CSS3, Material-UI
Backend | Spring Boot (Java), Flask, RESTful APIs
Database | PostgreSQL, MongoDB
Cloud & DevOps | Docker, Kubernetes, AWS (S3, Lambda, EC2, RDS)
Authentication | JWT, OAuth 2.0
Communication | WebSocket, Socket.io


<h3>Multimodal Fusion Strategy</h3>
<ol>
<li><strong>Early Fusion</strong>: Concatenation of features from all modalities</li>
<li><strong>Late Fusion</strong>: Weighted combination of individual modality predictions</li>
<li><strong>Hybrid Fusion</strong>: Combination of early and late fusion approaches</li>
<li><strong>Attention-based Fusion</strong>: Learned attention weights for optimal modality combination</li>
</ol>
<h2>Web Application</h2>
<h3>User Workflows</h3>
<h4>Patient Journey</h4>
<ol>
<li><strong>Registration</strong>: Secure account creation with profile setup</li>
<li><strong>Assessment</strong>: Interactive chatbot-based depression screening</li>
<li><strong>Results</strong>: Personalized depression assessment report</li>
<li><strong>Counselor Matching</strong>: Algorithm-based professional assignment</li>
<li><strong>Session Scheduling</strong>: Flexible appointment booking system</li>
<li><strong>Progress Tracking</strong>: Historical assessment tracking and trend analysis</li>
</ol>
<h4>Counselor Workflow</h4>
<ol>
<li><strong>Professional Registration</strong>: Verification and credential validation</li>
<li><strong>Patient Assignment</strong>: Intelligent matching based on specialization</li>
<li><strong>Session Management</strong>: Appointment scheduling and patient communication</li>
<li><strong>Assessment Review</strong>: Access to patient assessment history and results</li>
<li><strong>Progress Monitoring</strong>: Long-term patient progress tracking</li>
</ol>
<h3>Security Features</h3>
<ul>
<li><strong>Data Encryption</strong>: End-to-end encryption for all sensitive data</li>
<li><strong>Access Control</strong>: Role-based access control (RBAC) implementation</li>
<li><strong>Audit Logging</strong>: Comprehensive logging for compliance and security</li>
<li><strong>HIPAA Compliance</strong>: Healthcare data protection standards adherence</li>
</ul>
<h2>Installation Guide</h2>
<h3>Prerequisites</h3>
<ul>
<li>Python 3.8+</li>
<li>Node.js 14+</li>
<li>Java 11+</li>
<li>Docker &amp; Docker Compose</li>
<li>AWS CLI (for cloud deployment)</li>
</ul>
<h3>Local Development Setup</h3>
<h4>1. Clone Repository</h4>
<pre><code class="language-bash">git clone https://github.com/cepdnaclk/e19-4yp-Enhancing-Multimodal-Fusion-Techniques-for-Depression-Detection.git
cd e19-4yp-Enhancing-Multimodal-Fusion-Techniques-for-Depression-Detection
</code></pre>
<h4>2. Backend Setup</h4>
<pre><code class="language-bash"># Navigate to backend directory
cd backend

# Install dependencies
mvn clean install

# Configure application properties
cp application.properties.example application.properties
# Edit application.properties with your database and AWS credentials

# Run Spring Boot application
mvn spring-boot:run
</code></pre>
<h4>3. Frontend Setup</h4>
<pre><code class="language-bash"># Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Configure environment variables
cp .env.example .env
# Edit .env with backend API endpoints

# Start development server
npm start
</code></pre>
<h4>4. AI Processing Setup</h4>
<pre><code class="language-bash"># Navigate to AI processing directory
cd ai-processing

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install requirements
pip install -r requirements.txt

# Configure model paths and parameters
cp config.yml.example config.yml
# Edit config.yml with your model paths and parameters

# Start inference server
python app.py
</code></pre>
<h3>Docker Deployment</h3>
<pre><code class="language-bash"># Build and run with Docker Compose
docker-compose up --build

# For production deployment
docker-compose -f docker-compose.prod.yml up -d
</code></pre>
<h2>Usage Instructions</h2>
<h3>For Patients</h3>
<ol>
<li><strong>Account Creation</strong>: Register with email and basic demographic information</li>
<li><strong>Depression Screening</strong>: Complete the interactive chatbot questionnaire</li>
<li><strong>Review Results</strong>: Access personalized assessment reports</li>
<li><strong>Find Counselor</strong>: Browse and select from matched mental health professionals</li>
<li><strong>Schedule Session</strong>: Book appointments at convenient times</li>
<li><strong>Track Progress</strong>: Monitor depression assessment trends over time</li>
</ol>
<h3>For Counselors</h3>
<ol>
<li><strong>Professional Registration</strong>: Submit credentials for verification</li>
<li><strong>Profile Setup</strong>: Create detailed professional profile</li>
<li><strong>Patient Management</strong>: Access assigned patient list and assessment history</li>
<li><strong>Session Scheduling</strong>: Manage appointment calendar</li>
<li><strong>Progress Monitoring</strong>: Track patient improvement over time</li>
<li><strong>Communication</strong>: Secure messaging with patients</li>
</ol>
<h3>For Administrators</h3>
<ol>
<li><strong>User Management</strong>: Oversee patient and counselor accounts</li>
<li><strong>System Monitoring</strong>: Monitor application performance and usage</li>
<li><strong>Data Analytics</strong>: Access aggregated insights and trends</li>
<li><strong>Content Management</strong>: Update questionnaires and assessment criteria</li>
</ol>
<h2>API Documentation</h2>
<h3>Authentication Endpoints</h3>
<ul>
<li><code>POST /api/auth/register</code> - User registration</li>
<li><code>POST /api/auth/login</code> - User login</li>
<li><code>POST /api/auth/logout</code> - User logout</li>
<li><code>GET /api/auth/profile</code> - Get user profile</li>
</ul>
<h3>Assessment Endpoints</h3>
<ul>
<li><code>POST /api/assessments</code> - Create new assessment</li>
<li><code>GET /api/assessments</code> - Get user assessments</li>
<li><code>GET /api/assessments/{id}</code> - Get specific assessment</li>
<li><code>PUT /api/assessments/{id}</code> - Update assessment</li>
</ul>
<h3>Counselor Endpoints</h3>
<ul>
<li><code>GET /api/counselors</code> - List available counselors</li>
<li><code>GET /api/counselors/{id}</code> - Get counselor details</li>
<li><code>POST /api/counselors/match</code> - Get matched counselors</li>
</ul>
<h3>Session Endpoints</h3>
<ul>
<li><code>POST /api/sessions</code> - Schedule new session</li>
<li><code>GET /api/sessions</code> - Get user sessions</li>
<li><code>PUT /api/sessions/{id}</code> - Update session</li>
<li><code>DELETE /api/sessions/{id}</code> - Cancel session</li>
</ul>
<h2>Research Team</h2>
<h3>Team Members</h3>
<ul>
<li><strong>E/19/087, Dissanayaka M.A.S.R</strong> - <a href="mailto:e19087@eng.pdn.ac.lk">e19087@eng.pdn.ac.lk</a></li>
<li><strong>E/19/260, Neranji W.K.G.A.G</strong> - <a href="mailto:e19260@eng.pdn.ac.lk">e19260@eng.pdn.ac.lk</a></li>
<li><strong>E/19/264, Nishantha R.P.T</strong> - <a href="mailto:e19264@eng.pdn.ac.lk">e19264@eng.pdn.ac.lk</a></li>
</ul>
<h3>Supervisors</h3>
<ul>
<li><strong>Prof. Roshan Ragel</strong> - <a href="mailto:roshanr@eng.pdn.ac.lk">roshanr@eng.pdn.ac.lk</a></li>
<li><strong>Dhanushki Pavithya</strong> - <a href="mailto:e14240@ce.pdn.ac.lk">e14240@ce.pdn.ac.lk</a></li>
</ul>
<h2>Contributing</h2>
<p>We welcome contributions to this project! Please follow these guidelines:</p>
<h3>How to Contribute</h3>
<ol>
<li>Fork the repository</li>
<li>Create a feature branch (<code>git checkout -b feature/amazing-feature</code>)</li>
<li>Commit your changes (<code>git commit -m 'Add amazing feature'</code>)</li>
<li>Push to the branch (<code>git push origin feature/amazing-feature</code>)</li>
<li>Open a Pull Request</li>
</ol>
<h3>Code Style</h3>
<ul>
<li>Follow PEP 8 for Python code</li>
<li>Use ESLint configuration for JavaScript</li>
<li>Follow Java code conventions for Spring Boot</li>
<li>Include unit tests for new features</li>
</ul>
<h3>Reporting Issues</h3>
<ul>
<li>Use the GitHub issue tracker</li>
<li>Provide detailed description of the problem</li>
<li>Include steps to reproduce</li>
<li>Attach relevant logs or screenshots</li>
</ul>
<h2>License</h2>
<p>This project is licensed under the MIT License - see the <a href="https://claude.ai/chat/LICENSE">LICENSE</a> file for details.</p>
<h2>Acknowledgments</h2>
<ul>
<li>University of Peradeniya, Department of Computer Engineering</li>
<li>Mental health professionals who provided domain expertise</li>
<li>Open source communities for the tools and libraries used</li>
</ul>
<hr>
<h2>Links</h2>
<ul>
<li><a href="https://github.com/cepdnaclk/e19-4yp-Enhancing-Multimodal-Fusion-Techniques-for-Depression-Detection">Project Repository</a></li>
<li><a href="https://cepdnaclk.github.io/e19-4yp-Enhancing-Multimodal-Fusion-Techniques-for-Depression-Detection/">Project Page</a></li>
<li><a href="http://www.ce.pdn.ac.lk/">Department of Computer Engineering</a></li>
<li><a href="https://eng.pdn.ac.lk/">University of Peradeniya</a></li>
</ul>
<hr>
<p><em>For additional questions or support, please contact the research team or open an issue in the repository.</em></p></body></html># Enhancing Multimodal Fusion Techniques for Depression Detection

## Table of Contents
- [[Overview](https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#overview)](#overview)
- [[Key Features](https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#key-features)](#key-features)
- [[System Architecture](https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#system-architecture)](#system-architecture)
- [[Technology Stack](https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#technology-stack)](#technology-stack)
- [[Project Components](https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#project-components)](#project-components)
- [[Data Processing Pipeline](https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#data-processing-pipeline)](#data-processing-pipeline)
- [[Web Application](https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#web-application)](#web-application)
- [[Installation Guide](https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#installation-guide)](#installation-guide)
- [[Usage Instructions](https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#usage-instructions)](#usage-instructions)
- [[API Documentation](https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#api-documentation)](#api-documentation)
- [[Research Team](https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#research-team)](#research-team)
- [[Contributing](https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#contributing)](#contributing)
- [[License](https://claude.ai/chat/4fdd43a0-fefe-4299-bb47-4d949f5b0774#license)](#license)

## Overview

This project presents an innovative approach to depression detection through advanced multimodal fusion techniques. By combining audio, video, text, and clinical data, our system provides comprehensive mental health assessment capabilities with robust handling of real-world data challenges.

### Research Objectives
- Develop resilient multimodal fusion methods for depression detection
- Address critical challenges in missing modalities and class imbalance
- Integrate clinical data to enhance detection accuracy
- Create a user-friendly platform connecting patients with mental health professionals
- Provide accessible depression screening through intelligent chatbot interactions

## Key Features

### 🔧 Technical Innovations
- **Missing Modality Handling**: Advanced techniques to maintain performance when data is incomplete
- **Class Imbalance Resolution**: Sophisticated balancing methods to prevent overfitting
- **Clinical Data Integration**: Automated extraction of clinically relevant information from transcripts
- **Multimodal Fusion**: State-of-the-art fusion techniques combining multiple data types

### 💻 Platform Features
- **Counselor Channeling**: Professional mental health practitioner matching system
- **Interactive Chatbot**: AI-powered depression screening questionnaire
- **Real-time Communication**: WebSocket-based counselor-patient communication
- **Secure Data Handling**: HIPAA-compliant data processing and storage
- **Cloud Scalability**: AWS-based infrastructure for reliable service delivery

## System Architecture

### High-Level Architecture
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │    Backend      │    │  AI Processing  │
│   (React.js)    │◄──►│  (Spring Boot)  │◄──►│    (Python)     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                    ┌─────────────────┐
                    │  Cloud Storage  │
                    │     (AWS)       │
                    └─────────────────┘
```

### Component Breakdown

#### Frontend Layer (React.js)
- **User Dashboard**: Personal depression assessment history and trend visualization
- **Counselor Portal**: Comprehensive interface for mental health professionals
- **Chatbot Interface**: Interactive depression screening questionnaire system
- **Real-time Communication**: WebSocket integration for seamless counselor-patient interaction
- **File Upload Components**: Secure multimedia data upload functionality
- **Authentication Module**: Robust user login, registration, and session management

#### Backend Layer (Spring Boot)
- **RESTful API Gateway**: Centralized endpoint management for frontend communication
- **Authentication Service**: JWT-based secure user authentication and authorization
- **User Management Service**: Comprehensive user profiles, roles, and permissions system
- **Counselor Matching Service**: Intelligent algorithm-based counselor assignment
- **Session Management**: Advanced counseling session scheduling and tracking
- **Data Processing Coordinator**: Orchestration of AI model inference requests
- **Notification Service**: Multi-channel notifications (email/SMS) for appointments and results

#### AI Processing Layer (Python)
- **Model Inference API**: High-performance serving of trained depression detection models
- **Multimodal Fusion Service**: Advanced combination of audio, video, and text predictions
- **Feature Extraction Services**: Efficient processing of raw data into model-ready features
- **Clinical Data Processor**: Automated extraction of clinically relevant information

#### Cloud Infrastructure (AWS)
- **S3 Storage**: Scalable storage for raw and processed multimedia files
- **Lambda Functions**: Serverless data preprocessing triggers
- **EC2 Instances**: Compute resources for model training and inference
- **RDS**: Managed database services for application data

## Technology Stack

| Component | Technologies |
|-----------|--------------|
| **AI/ML Development** | Python, PyTorch, NumPy, Pandas, Scikit-learn, OpenCV |
| **Frontend** | React.js, JavaScript, HTML5, CSS3, Material-UI |
| **Backend** | Spring Boot (Java), Flask, RESTful APIs |
| **Database** | PostgreSQL, MongoDB |
| **Cloud & DevOps** | Docker, Kubernetes, AWS (S3, Lambda, EC2, RDS) |
| **Authentication** | JWT, OAuth 2.0 |
| **Communication** | WebSocket, Socket.io |

## Project Components

### 1. Data Processing & Model Training
- **Multimodal Data Preprocessing**: Comprehensive preprocessing pipelines for audio, video, text, and clinical data
- **Missing Modality Handling**: Robust techniques to maintain model performance with incomplete data
- **Class Imbalance Management**: Advanced balancing methods including SMOTE, undersampling, and cost-sensitive learning
- **Feature Engineering**: Automated extraction of meaningful features from raw multimodal data
- **Model Training**: Deep learning model development using PyTorch with cross-validation

### 2. Web Application Development
- **Frontend Development**: Modern React.js application with responsive design
- **Backend Services**: Microservices architecture using Spring Boot
- **Database Design**: Optimized schema for user data, sessions, and model results
- **API Development**: RESTful services for seamless frontend-backend communication

### 3. Cloud Deployment & Infrastructure
- **Containerization**: Docker containers for consistent deployment across environments
- **Orchestration**: Kubernetes for scalable container management
- **Cloud Services**: AWS integration for storage, compute, and serverless functions
- **Monitoring**: Application performance monitoring and logging

## Data Processing Pipeline

### Data Types and Preprocessing Methods

| Data Type | Preprocessing Steps | Output |
|-----------|-------------------|--------|
| **Audio Data** | • Noise reduction<br>• Feature extraction (MFCC, spectral features)<br>• Normalization<br>• Silence removal | Audio feature vectors |
| **Video Data** | • Frame extraction<br>• Facial landmark detection<br>• Emotion recognition<br>• Action unit analysis | Visual feature vectors |
| **Text Data** | • Tokenization<br>• Sentiment analysis<br>• Named entity recognition<br>• Clinical keyword extraction | Text embeddings |
| **Clinical Data** | • Medical term extraction<br>• Symptom identification<br>• Severity scoring<br>• Timeline analysis | Clinical feature vectors |

### Multimodal Fusion Strategy
1. **Early Fusion**: Concatenation of features from all modalities
2. **Late Fusion**: Weighted combination of individual modality predictions
3. **Hybrid Fusion**: Combination of early and late fusion approaches
4. **Attention-based Fusion**: Learned attention weights for optimal modality combination

## Web Application

### User Workflows

#### Patient Journey
1. **Registration**: Secure account creation with profile setup
2. **Assessment**: Interactive chatbot-based depression screening
3. **Results**: Personalized depression assessment report
4. **Counselor Matching**: Algorithm-based professional assignment
5. **Session Scheduling**: Flexible appointment booking system
6. **Progress Tracking**: Historical assessment tracking and trend analysis

#### Counselor Workflow
1. **Professional Registration**: Verification and credential validation
2. **Patient Assignment**: Intelligent matching based on specialization
3. **Session Management**: Appointment scheduling and patient communication
4. **Assessment Review**: Access to patient assessment history and results
5. **Progress Monitoring**: Long-term patient progress tracking

### Security Features
- **Data Encryption**: End-to-end encryption for all sensitive data
- **Access Control**: Role-based access control (RBAC) implementation
- **Audit Logging**: Comprehensive logging for compliance and security
- **HIPAA Compliance**: Healthcare data protection standards adherence

## Installation Guide

### Prerequisites
- Python 3.8+
- Node.js 14+
- Java 11+
- Docker & Docker Compose
- AWS CLI (for cloud deployment)

### Local Development Setup

#### 1. Clone Repository
```bash
git clone https://github.com/cepdnaclk/e19-4yp-Enhancing-Multimodal-Fusion-Techniques-for-Depression-Detection.git
cd e19-4yp-Enhancing-Multimodal-Fusion-Techniques-for-Depression-Detection
```

#### 2. Backend Setup
```bash
# Navigate to backend directory
cd backend

# Install dependencies
mvn clean install

# Configure application properties
cp application.properties.example application.properties
# Edit application.properties with your database and AWS credentials

# Run Spring Boot application
mvn spring-boot:run
```

#### 3. Frontend Setup
```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Configure environment variables
cp .env.example .env
# Edit .env with backend API endpoints

# Start development server
npm start
```

#### 4. AI Processing Setup
```bash
# Navigate to AI processing directory
cd ai-processing

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install requirements
pip install -r requirements.txt

# Configure model paths and parameters
cp config.yml.example config.yml
# Edit config.yml with your model paths and parameters

# Start inference server
python app.py
```

### Docker Deployment
```bash
# Build and run with Docker Compose
docker-compose up --build

# For production deployment
docker-compose -f docker-compose.prod.yml up -d
```

## Usage Instructions

### For Patients
1. **Account Creation**: Register with email and basic demographic information
2. **Depression Screening**: Complete the interactive chatbot questionnaire
3. **Review Results**: Access personalized assessment reports
4. **Find Counselor**: Browse and select from matched mental health professionals
5. **Schedule Session**: Book appointments at convenient times
6. **Track Progress**: Monitor depression assessment trends over time

### For Counselors
1. **Professional Registration**: Submit credentials for verification
2. **Profile Setup**: Create detailed professional profile
3. **Patient Management**: Access assigned patient list and assessment history
4. **Session Scheduling**: Manage appointment calendar
5. **Progress Monitoring**: Track patient improvement over time
6. **Communication**: Secure messaging with patients

### For Administrators
1. **User Management**: Oversee patient and counselor accounts
2. **System Monitoring**: Monitor application performance and usage
3. **Data Analytics**: Access aggregated insights and trends
4. **Content Management**: Update questionnaires and assessment criteria

## API Documentation

### Authentication Endpoints
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout
- `GET /api/auth/profile` - Get user profile

### Assessment Endpoints
- `POST /api/assessments` - Create new assessment
- `GET /api/assessments` - Get user assessments
- `GET /api/assessments/{id}` - Get specific assessment
- `PUT /api/assessments/{id}` - Update assessment

### Counselor Endpoints
- `GET /api/counselors` - List available counselors
- `GET /api/counselors/{id}` - Get counselor details
- `POST /api/counselors/match` - Get matched counselors

### Session Endpoints
- `POST /api/sessions` - Schedule new session
- `GET /api/sessions` - Get user sessions
- `PUT /api/sessions/{id}` - Update session
- `DELETE /api/sessions/{id}` - Cancel session

## Research Team

### Team Members
- **E/19/087, Dissanayaka M.A.S.R** - [[e19087@eng.pdn.ac.lk](mailto:e19087@eng.pdn.ac.lk)](mailto:e19087@eng.pdn.ac.lk)
- **E/19/260, Neranji W.K.G.A.G** - [[e19260@eng.pdn.ac.lk](mailto:e19260@eng.pdn.ac.lk)](mailto:e19260@eng.pdn.ac.lk)
- **E/19/264, Nishantha R.P.T** - [[e19264@eng.pdn.ac.lk](mailto:e19264@eng.pdn.ac.lk)](mailto:e19264@eng.pdn.ac.lk)

### Supervisors
- **Prof. Roshan Ragel** - [[roshanr@eng.pdn.ac.lk](mailto:roshanr@eng.pdn.ac.lk)](mailto:roshanr@eng.pdn.ac.lk)
- **Dhanushki Pavithya** - [[e14240@ce.pdn.ac.lk](mailto:e14240@ce.pdn.ac.lk)](mailto:e14240@ce.pdn.ac.lk)

## Contributing

We welcome contributions to this project! Please follow these guidelines:

### How to Contribute
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Code Style
- Follow PEP 8 for Python code
- Use ESLint configuration for JavaScript
- Follow Java code conventions for Spring Boot
- Include unit tests for new features

### Reporting Issues
- Use the GitHub issue tracker
- Provide detailed description of the problem
- Include steps to reproduce
- Attach relevant logs or screenshots

## License

This project is licensed under the MIT License - see the [[LICENSE](https://claude.ai/chat/LICENSE)](LICENSE) file for details.

## Acknowledgments

- University of Peradeniya, Department of Computer Engineering
- Mental health professionals who provided domain expertise
- Open source communities for the tools and libraries used

---

## Links
- [[Project Repository](https://github.com/cepdnaclk/e19-4yp-Enhancing-Multimodal-Fusion-Techniques-for-Depression-Detection)](https://github.com/cepdnaclk/e19-4yp-Enhancing-Multimodal-Fusion-Techniques-for-Depression-Detection)
- [[Project Page](https://cepdnaclk.github.io/e19-4yp-Enhancing-Multimodal-Fusion-Techniques-for-Depression-Detection/)](https://cepdnaclk.github.io/e19-4yp-Enhancing-Multimodal-Fusion-Techniques-for-Depression-Detection/)
- [[Department of Computer Engineering](http://www.ce.pdn.ac.lk/)](http://www.ce.pdn.ac.lk/)
- [[University of Peradeniya](https://eng.pdn.ac.lk/)](https://eng.pdn.ac.lk/)

---

*For additional questions or support, please contact the research team or open an issue in the repository.*