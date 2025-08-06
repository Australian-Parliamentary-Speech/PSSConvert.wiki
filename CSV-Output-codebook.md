# CSV File Format codebook

## House csv files

# Australian Parliamentary Hansard CSV Data Codebook

## Overview

This codebook documents the structure and content of the Australian Parliamentary Hansard CSV files processed by the `hansardR` package. Each CSV file represents one parliamentary sitting day and contains structured data about speeches, questions, answers, and procedural elements.

## File Naming Convention

**Format**: `YYYY-MM-DD_edit_step7.csv`

**Examples**:
- `2025-02-04_edit_step7.csv` - House sitting on 4 February 2025
- `2024-11-21_edit_step7.csv` - House sitting on 21 November 2024

## Data Structure

Each CSV file contains **19 columns** with the following structure:

| Column Name | Data Type | Description | Example Values |
|-------------|-----------|-------------|----------------|
| `question_flag` | Integer | Indicates if record is a question | `0` (not question), `1` (is question) |
| `answer_flag` | Integer | Indicates if record is an answer | `0` (not answer), `1` (is answer) |
| `interjection_flag` | Integer | Indicates if record is an interjection | `0` (not interjection), `1` (is interjection) |
| `speech_flag` | Integer | Indicates if record is a formal speech | `0` (not speech), `1` (is speech) |
| `chamber_flag` | Integer | Chamber identifier | `1` (House of Representatives), `2` (Senate) |
| `stage_direction_flag` | Integer | Indicates procedural/stage directions | `0` (not stage direction), `1` (is stage direction) |
| `speaker_no` | Integer | Sequential speaker number within session | `1`, `2`, `3`, etc. |
| `name` | String | Full name of speaker | `"Dick, Milton MP"`, `"Albanese, Anthony MP"` |
| `name.id` | String | Unique identifier for speaker | `"53517"`, `"R36"`, `"00AKI"` |
| `electorate` | String | Electoral division represented | `"Oxley"`, `"Grayndler"`, `"Dickson"` |
| `party` | String | Political party affiliation | `"ALP"`, `"LNP"`, `"LP"`, `"NATS"`, `"AG"`, `"IND"` |
| `role` | Float | Speaker role (currently unused) | `N/A` |
| `page.no` | Float | Page number in original Hansard | `1.0`, `2.5`, `45.0` |
| `content` | String | Text content of speech/intervention | Full speech text, questions, procedural statements |
| `subdebateinfo` | String | Specific topic within broader debate | `"Member for Hinkler"`, `"Climate Change Policy"` |
| `debateinfo` | String | Major debate category | `"QUESTIONS WITHOUT NOTICE"`, `"BILLS"` |
| `path` | String | XML path for source traceability | `"/hansard/chamber.xscript/debate[1]/..."` |
| `Speaker` | String | Speaker information with formatting | `"The SPEAKER "`, `"Mr ALBANESE "` |
| `Time` | String | Time of intervention | `"(12:04):"`, `"(15:30):"` |

## Data Types and Missing Values

### Missing Value Representation
- **String fields**: `"N/A"` indicates missing or not applicable values
- **Numeric fields**: `N/A` or actual `NA` values
- **Boolean flags**: `0` (false) or `1` (true)

### Data Quality Notes
- **Speaker identification**: Not all records have speaker information (e.g., procedural statements)
- **Time stamps**: Available for most substantial contributions
- **Content length**: Varies from 3 characters (procedural) to 70,000+ characters (major speeches)
- **Party affiliations**: May be missing for some speakers or procedural entries

## Record Types

The CSV files contain several types of parliamentary records, identified by flag combinations:

### 1. Procedural Records
- **Stage directions**: `stage_direction_flag = 1`
- **Session opening**: Date stamps, prayer readings, acknowledgements
- **Example**: `"Tuesday, 4 February 2025"`

### 2. Questions
- **Question flag**: `question_flag = 1`
- **Speaker identified**: Usually opposition members
- **Time stamped**: Most questions have time information
- **Example**: Questions during Question Time

### 3. Answers  
- **Answer flag**: `answer_flag = 1`
- **Speaker identified**: Usually government ministers
- **Linked content**: Responses to specific questions

### 4. Formal Speeches
- **Speech flag**: `speech_flag = 1`
- **Substantial content**: Longer contributions during debates
- **Topic identified**: Associated with specific debate categories

### 5. Interjections
- **Interjection flag**: `interjection_flag = 1`
- **Brief content**: Short interruptions or comments
- **Speaker identified**: Various members

## Debate Categories

The `debateinfo` field contains standardised debate categories:

| Category | Description |
|----------|-------------|
| `PARLIAMENTARY REPRESENTATION` | Member resignations, appointments |
| `BUSINESS` | Procedural motions, house business |
| `BILLS` | Legislation discussion and voting |
| `MOTIONS` | Formal motions and resolutions |
| `STATEMENTS BY MEMBERS` | Individual member statements |
| `CONDOLENCES` | Condolence motions and tributes |
| `QUESTIONS WITHOUT NOTICE` | Question Time |
| `QUESTIONS WITHOUT NOTICE: ADDITIONAL ANSWERS` | Supplementary answers |
| `QUESTIONS TO THE SPEAKER` | Parliamentary procedure questions |
| `DOCUMENTS` | Tabling of documents |
| `MATTERS OF PUBLIC IMPORTANCE` | MPI debates |
| `COMMITTEES` | Committee reports and business |
| `ADJOURNMENT` | End of sitting day speeches |
| `CONSTITUENCY STATEMENTS` | Local electorate matters |
| `GRIEVANCE DEBATE` | Formal grievance procedures |

## Political Party Codes

| Code | Party Name |
|------|------------|
| `ALP` | Australian Labor Party |
| `LNP` | Liberal National Party |
| `LP` | Liberal Party |
| `NATS` | The Nationals |
| `AG` | Australian Greens |
| `CA` | Centre Alliance |
| `IND` | Independent |

## Data Processing Notes

### Pre-processing Steps
- Files represent final processing step (`step7`) of parliamentary transcript parsing
- XML structure preserved in `path` field for source traceability  
- Content cleaned and structured for analysis
- Speaker identification linked to parliamentary records

### Quality Considerations
- **Temporal coverage**: Files span 1901-2025 (124 years)
- **Completeness**: Not all sitting days may be available for all years
- **Consistency**: Column structure standardised across all years
- **Size variation**: Files range from ~100 to 1000+ records per sitting day

## Senate CSV Format

### Structural Compatibility

Senate CSV files use **identical column structure** to House of Representatives files (19 columns, same data types). The `hansardR` package processes both chambers without modification.

### Key Differences from House Files

#### 1. Chamber Leadership
- **Senate**: References to `"PRESIDENT"` instead of `"SPEAKER"`
- **Example**: `"The PRESIDENT (Senator the Hon. Sue Lines) took the chair at 09:00"`
- **House equivalent**: `"The SPEAKER (Hon. Milton Dick) took the chair at 12:00"`

#### 2. Member Identification
- **Title format**: Members identified as `"Senator"` rather than `"MP"`
- **Name patterns**: 
  - `"Watt, Sen Murray"` 
  - `"Grogan, Sen Karen (The ACTING DEPUTY PRESIDENT)"`
- **Role information**: May include Senate-specific roles like `"The ACTING DEPUTY PRESIDENT"`

#### 3. Electoral Representation
- **Senate**: `electorate` field contains **states and territories**
- **Values**: `"Queensland"`, `"South Australia"`, `"Western Australia"`, `"Victoria"`, `"Tasmania"`, `"Australian Capital Territory"`, `"New South Wales"`
- **House equivalent**: Electoral divisions like `"Oxley"`, `"Grayndler"`, `"Dickson"`

#### 4. Political Parties
Senate files include additional parties not typically seen in House files:

| Code | Party Name | Notes |
|------|------------|-------|
| `ALP` | Australian Labor Party | Same as House |
| `LP` | Liberal Party | Same as House |
| `AG` | Australian Greens | Same as House |
| `NATS` | The Nationals | Same as House |
| `IND` | Independent | Same as House |
| `PHON` | Pauline Hanson's One Nation | Senate-specific appearance |
| `AV` | Australia's Voice | Minor party |
| `PFP` | People's First Party | Minor party |

#### 5. Debate Categories
Senate includes chamber-specific debate types:

| Senate Debate Category | House Equivalent | Notes |
|------------------------|------------------|-------|
| `STATEMENTS BY SENATORS` | `STATEMENTS BY MEMBERS` | Chamber-specific terminology |
| `QUESTIONS WITHOUT NOTICE: TAKE NOTE OF ANSWERS` | Not applicable | Senate-specific procedure |
| `BUDGET` | `BUDGET` (may appear differently) | Senate budget procedures |
| `BILLS` | `BILLS` | Same legislative process |
| `COMMITTEES` | `COMMITTEES` | Same committee system |
| `MOTIONS` | `MOTIONS` | Same procedural motions |


## Usage in Research

This structured format enables:
- **Longitudinal analysis** of parliamentary discourse (1901-2025)
- **Speaker-level analysis** with party and electorate information
- **Topic tracking** through debate categorisation
- **Temporal patterns** with precise time stamps
- **Content analysis** with full speech text
- **Network analysis** of parliamentary interactions

## Technical Specifications

### File Characteristics
- **Encoding**: UTF-8
- **Delimiter**: Comma (`,`)
- **Quote character**: Double quotes (`"`)
- **Header row**: Yes (column names in first row)
- **Average file size**: 50KB - 2MB per sitting day

### Database Mapping
When imported via `hansardR`, the CSV structure maps to a normalised database schema:
- **sessions** table: One record per CSV file
- **members** table: Unique speakers with temporal tracking
- **debates** table: Hierarchical debate structure
- **speeches** table: Individual records with full metadata

## Change Log

| Version | Date | Changes |
|---------|------|---------|
| step7 | Current | Final processed format documented here |
| step6 | Previous | Earlier processing stage (structure may differ) |
| step5 | Previous | Earlier processing stage (structure may differ) |

