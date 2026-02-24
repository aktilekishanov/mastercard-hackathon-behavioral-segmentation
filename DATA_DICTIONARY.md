# Data Dictionary

This document provides a comprehensive description of all features used in the behavioral segmentation project, including both input features from the raw data and engineered features created during the analysis.

## Input Features

### Transaction Identifiers
| Feature | Type | Description |
|---------|------|-------------|
| `transaction_id` | string | Unique identifier for each transaction |
| `card_id` | Int64 | Unique identifier for each card |

### Temporal Features
| Feature | Type | Description |
|---------|------|-------------|
| `transaction_timestamp` | datetime64[us] | Date and time of the transaction |
| `expiry_date` | string | Card expiration date in MM/YY format |

### Card Information
| Feature | Type | Description |
|---------|------|-------------|
| `issuer_bank_name` | object | Name of the bank that issued the card |

### Merchant Information
| Feature | Type | Description |
|---------|------|-------------|
| `merchant_id` | Int64 | Unique identifier for the merchant |
| `merchant_mcc` | Int64 | Merchant Category Code |
| `mcc_category` | string | Category description of the merchant (e.g., Electronics & Software, Grocery & Food Markets) |
| `merchant_city` | string | City where the transaction occurred |

### Transaction Details
| Feature | Type | Description |
|---------|------|-------------|
| `transaction_type` | string | Type of transaction (e.g., POS, ECOM, BILL_PAYMENT, P2P_IN, ATM_WITHDRAWAL) |
| `transaction_amount_kzt` | Float64 | Transaction amount in KZT |
| `original_amount` | Float64 | Original transaction amount (if different from KZT) |
| `transaction_currency` | string | Currency of the transaction |

### Technical Details
| Feature | Type | Description |
|---------|------|-------------|
| `acquirer_country_iso` | string | Country code of the acquiring bank |
| `pos_entry_mode` | string | Method of card entry (e.g., Chip, Contactless, QR_Code, ECOM) |
| `wallet_type` | string | Type of digital wallet used (e.g., Apple Pay, Google Pay, Samsung Pay, Bank's QR) |

## Engineered Features

### Volume & Intensity Features
| Feature | Type | Description | Business Relevance |
|---------|------|-------------|-------------------|
| `txn_count` | int | Total number of transactions | Indicates overall card usage intensity |
| `total_amount` | float | Sum of all transaction amounts in KZT | Total spending volume |
| `avg_txn_amount` | float | Mean transaction amount | Typical transaction size |
| `active_days` | int | Number of unique days with transactions | Usage frequency |
| `txn_per_day` | float | Average number of transactions per active day | Daily engagement level |
| `days_active_ratio` | float | Ratio of active days to total days in the period | Usage consistency |

### Channel & Usage Type Mix
| Feature | Type | Description | Business Relevance |
|---------|------|-------------|-------------------|
| `pct_pos` | float | Percentage of POS transactions | In-store shopping preference |
| `pct_ecom` | float | Percentage of ECOM transactions | Online shopping behavior |
| `pct_atm` | float | Percentage of ATM withdrawals | Cash usage pattern |
| `pct_billpay` | float | Percentage of bill payments | Bill payment behavior |
| `pct_p2p` | float | Percentage of P2P transactions | Peer-to-peer transfer usage |
| `pct_salary` | float | Percentage of salary transactions | Income source identification |

### Technology Adoption Features
| Feature | Type | Description | Business Relevance |
|---------|------|-------------|-------------------|
| `pct_qr` | float | Percentage of QR code transactions | QR payment adoption |
| `pct_contactless` | float | Percentage of contactless transactions | Contactless payment usage |
| `pct_chip` | float | Percentage of chip transactions | Traditional card usage |
| `pct_wallet` | float | Percentage of digital wallet transactions | Digital wallet adoption |
| `wallet_type_diversity` | int | Number of unique wallet types used | Digital payment flexibility |

### Merchant Category (MCC) Features
| Feature | Type | Description | Business Relevance |
|---------|------|-------------|-------------------|
| `unique_mcc_count` | int | Number of unique merchant categories used | Spending diversity |
| `top_mcc_ratio` | float | Share of transactions in most-used merchant category | Category loyalty |
| `mcc_entropy` | float | Entropy of merchant category distribution | Spending pattern diversity |

### Currency & Location Features
| Feature | Type | Description | Business Relevance |
|---------|------|-------------|-------------------|
| `foreign_txn_ratio` | float | Percentage of transactions in non-KZT currencies | International usage |
| `num_foreign_currencies` | int | Number of unique foreign currencies used | International travel/usage |
| `merchant_city_diversity` | int | Number of unique cities where transactions occurred | Geographic mobility |

### Behavioral Patterns
| Feature | Type | Description | Business Relevance |
|---------|------|-------------|-------------------|
| `category_diversity` | int | Number of unique merchant categories | Spending variety |
| `weekend_ratio` | float | Ratio of weekend to weekday transactions | Weekend shopping behavior |
| `high_value_ratio` | float | Ratio of high-value transactions | Premium spending pattern |
| `location_diversity` | int | Number of unique merchant locations | Shopping location variety |
| `digital_adoption` | float | Ratio of digital wallet transactions | Digital payment adoption |

## Feature Engineering Process

1. **Data Cleaning**
   - Handling missing values
   - Removing outliers
   - Standardizing formats

2. **Feature Creation**
   - Aggregation of transaction data
   - Calculation of ratios and percentages
   - Creation of diversity metrics

3. **Feature Selection**
   - Correlation analysis
   - Feature importance assessment
   - Dimensionality reduction using PCA

4. **Feature Scaling**
   - Standardization of numerical features
   - Handling of categorical variables
   - Normalization for clustering
