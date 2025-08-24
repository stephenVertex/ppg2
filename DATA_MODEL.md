# Content Tracking Data Model

## Overview
This data model defines how we track and organize content across multiple channels, with a hierarchical structure that flows from core entities to various content types. The model is designed to be flexible and can accommodate any type of foundational entity.

## Core Entities

### 1. CORE
The foundational element that serves as the basis for all content creation.

**Characteristics:**
- The definitional, non-shareable essence of what content is built around
- Could be: product features, intellectual property, business principles, real estate properties, research findings, etc.
- Serves as the anchor point for all related content
- May have proprietary or sensitive aspects that cannot be directly shared

**Attributes:**
- `core_id`: Unique identifier
- `name`: Core entity name
- `type`: product_feature, principle, real_estate, idea, research, etc.
- `description`: Internal description
- `core_essence`: The definitional element (code, principle, property details, etc.)
- `shareability`: none, limited, public (defines what can be shared)
- `created_date`: When the core was established
- `status`: Active/Deprecated/In Development
- `owner`: Person/team responsible for the core

### 2. PRIMARY CONTENT
Direct content specifically about a single CORE entity.

**Characteristics:**
- Directly produced content promoting/explaining a specific CORE
- Can serve as the public representation of a CORE
- One piece per channel can be designated as "seminal" content
- Multiple PRIMARY content pieces can exist for the same CORE across different channels

**Attributes:**
- `content_id`: Unique identifier
- `core_id`: Foreign key to CORE
- `channel_id`: Foreign key to CHANNEL
- `title`: Content title
- `url`: Content URL/location
- `publish_date`: When content was published
- `is_seminal`: Boolean indicating if this is the primary piece for this CORE on this channel
- `content_type`: blog_post, video, feature_page, whitepaper, case_study, listing, etc.
- `status`: Published/Draft/Archived
- `author`: Content creator
- `engagement_metrics`: Views, shares, conversions, etc.

### 3. SECONDARY CONTENT (Aggregator Content)
Content that references multiple CORE entities, PRIMARY CONTENT, or other SECONDARY CONTENT.

**Characteristics:**
- References multiple entities (CORE, PRIMARY, or other SECONDARY content)
- Examples: newsletters, webinars, comparison guides, market reports, portfolio overviews
- Even content focusing on a single CORE can be SECONDARY if it's positioned as an aggregated view

**Attributes:**
- `content_id`: Unique identifier
- `channel_id`: Foreign key to CHANNEL
- `title`: Content title
- `url`: Content URL/location
- `publish_date`: When content was published
- `content_type`: newsletter, webinar, comparison, report, portfolio, livestream, etc.
- `status`: Published/Draft/Archived
- `author`: Content creator
- `aggregation_theme`: The unifying theme (e.g., "cost optimization", "market trends", "best practices")

### 4. CHANNELS
Platforms or mediums where content is published.

**Characteristics:**
- Can host both PRIMARY and SECONDARY content
- Each channel can have one seminal PRIMARY content piece per CORE

**Attributes:**
- `channel_id`: Unique identifier
- `name`: Channel name (e.g., "Blog", "YouTube", "Documentation", "MLS", "Newsletter")
- `type`: blog, video, documentation, social, marketplace, email, etc.
- `base_url`: Primary URL for the channel
- `audience`: Internal/External/Partner/Customer
- `status`: Active/Inactive

## Relationships

### CORE ↔ PRIMARY CONTENT
- **One-to-Many**: One CORE can have multiple PRIMARY content pieces
- **Channel Constraint**: Only one PRIMARY content per CORE per channel can be marked as "seminal"

### PRIMARY/SECONDARY CONTENT ↔ CHANNELS
- **Many-to-One**: Multiple content pieces can belong to one channel
- **Content Type Flexibility**: Same channel can host both PRIMARY and SECONDARY content

### SECONDARY CONTENT ↔ CORE/PRIMARY CONTENT
- **Many-to-Many**: SECONDARY content can reference multiple CORE entities and PRIMARY content pieces
- **Implemented via junction table**: `content_references`

## Junction Tables

### content_references
Tracks what SECONDARY content references.

**Attributes:**
- `reference_id`: Unique identifier
- `secondary_content_id`: Foreign key to SECONDARY content
- `referenced_type`: 'CORE', 'PRIMARY', or 'SECONDARY'
- `referenced_id`: ID of the referenced entity
- `reference_context`: Optional description of how it's referenced
- `prominence`: Primary/Secondary/Mention (how prominently it's featured)

## Business Rules

1. **Seminal Content**: Only one PRIMARY content piece per CORE per channel can be marked as seminal
2. **Channel Flexibility**: Channels can host both PRIMARY and SECONDARY content types
3. **Content Classification**: Any content format can be either PRIMARY or SECONDARY depending on its focus
4. **Reference Tracking**: SECONDARY content must reference at least one other entity (CORE, PRIMARY, or SECONDARY)
5. **Aggregation Logic**: Content that synthesizes or compares multiple entities is always SECONDARY

## Example Scenarios

### Scenario 1: Real Estate Context
- **CORE**: Luxury Waterfront Property (123 Ocean Drive)
- **PRIMARY CONTENT**:
  - MLS Listing: Property details and photos (seminal for MLS channel)
  - YouTube video: Virtual tour of the property (seminal for YouTube channel)
  - Feature page: Dedicated property showcase (seminal for Website channel)
- **SECONDARY CONTENT**:
  - Market Report: "Waterfront Properties Q3 Analysis" (references multiple CORE properties)
  - Newsletter: "Featured Properties This Month" (references multiple PRIMARY content pieces)

### Scenario 2: Product Feature Context
- **CORE**: Advanced Analytics Dashboard Feature
- **PRIMARY CONTENT**:
  - Documentation: Feature specification (seminal for Docs channel)
  - Demo Video: Feature walkthrough (seminal for YouTube channel)
  - Blog Post: "Introducing Advanced Analytics" (seminal for Blog channel)
- **SECONDARY CONTENT**:
  - Webinar: "5 Ways to Improve Your Analytics" (references multiple CORE features)
  - Comparison Guide: "Analytics Tools Compared" (references multiple PRIMARY content pieces)

### Scenario 3: Business Principle Context
- **CORE**: "Customer-First Decision Making" Principle
- **PRIMARY CONTENT**:
  - Whitepaper: "The Customer-First Approach" (seminal for Publications channel)
  - Training Module: Implementation guide (seminal for Learning channel)
- **SECONDARY CONTENT**:
  - Annual Report: Company values overview (references multiple CORE principles)
  - Case Study: How the principle was applied in specific situation

## Data Integrity Constraints

1. Each CORE should have at least one PRIMARY content piece (for discoverability)
2. Seminal content flag can only be true for one PRIMARY content per CORE per channel
3. SECONDARY content must have at least one reference in the junction table
4. All content must be associated with a valid channel
5. Publication dates cannot be in the future for published content
6. Core entities marked as "none" shareability should not have public PRIMARY content