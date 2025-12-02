# Ad Astra

A locally hosted web-based astronomical search and observability platform that connects you to the cosmos. Search across multiple professional astronomical databases, discover celestial objects, and find what's observable from your location at a specified time.

## 🌟 Key Features

### 🔍 **Universal Object Search**
- **Multi-Database Integration**: Searches SIMBAD, Vizier, and NED simultaneously
- **Intelligent Type Recognition**: Automatically translates technical object classifications to plain English
- **Cross-Reference Links**: Direct Wikipedia and Google search integration for deeper research
- **Export Capabilities**: Download results as JSON or CSV for further analysis

### 🌍 **Real-Time Sky Observability**
- **Location-Based Calculations**: Manual coordinate entry with timezone support
- **Time-Specific Analysis**: Find what's observable at any date and time
- **Dual Search Modes**:
  - ⚡ **Fast Catalog Mode**: Quick search through curated objects (~100-200 results)
  - 🌌 **Comprehensive Sky Survey**: Systematic grid-based sky search (~500-2000+ results)
- **Smart Filtering**: Customizable altitude and magnitude thresholds
- **Live Progress Tracking**: Real-time updates during comprehensive surveys
- **Altitude-Sorted Results**: Objects automatically sorted by observability

### 🎯 **Advanced Functionality**
- **Coordinate Transformations**: Automatic conversion between celestial coordinate systems
- **Magnitude Analysis**: Visual and Blue magnitude display when available
- **Multi-Catalog Integration**: Seamlessly combines data from professional astronomical sources
- **Error-Resilient Networking**: Automatic retry logic and graceful fallback systems

## 🚀 Quick Start

### **Option 1: Automated Installation (Recommended)**
```bash
# Clone or download the project
cd ad_astra
chmod +x install.sh
./install.sh
```

### **Option 2: Manual Installation**
```bash
# Ensure Python 3.7+ is installed
python3 --version

# Install dependencies
pip3 install -r requirements.txt

# Start the application
python3 adastra_app.py

# Or use the launcher script
chmod +x start.sh
./start.sh
```

**Access the application**: Open **http://localhost:5000** in your web browser

## 📖 Usage Guide

### **1. Object Search**
**Search any celestial object by name or catalog designation:**

**Examples:**
- **Messier Objects**: `M31`, `M42`, `M57`, `M81`
- **NGC Catalog**: `NGC 224`, `NGC 1976`, `NGC 6720`
- **Star Names**: `Vega`, `Sirius`, `Polaris`, `Betelgeuse`
- **HD Catalog**: `HD 172167`, `HD 172149`
- **HIP Catalog**: `HIP 91262`, `HIP 87901`
- **Common Names**: `Andromeda Galaxy`, `Orion Nebula`, `Ring Nebula`

**Features:**
- View detailed coordinates, magnitude, and object classification
- Access Wikipedia and Google search links for additional research  
- Export search results as JSON or CSV files
- Get plain English descriptions of technical object types

### **2. Observable Objects Analysis**

**Step-by-Step Process:**

1. **Enter Your Location**
   - **Latitude**: Your location in degrees (-90 to 90, negative for South)
   - **Longitude**: Your location in degrees (-180 to 180, negative for West)
   - **Timezone**: Select your local timezone from the dropdown

2. **Set Observation Parameters**
   - **Date**: When you want to observe (defaults to today)
   - **Time**: Local observation time (24-hour format)
   - **Minimum Altitude**: Objects must be at least this high above horizon (degrees)
   - **Maximum Magnitude**: Faintest objects to include (lower = brighter)

3. **Choose Search Mode**
   - ✅ **Comprehensive Sky Survey**: Complete systematic search of visible sky
     - Searches SIMBAD + Hipparcos + Gaia DR3 + Bright Star + 2MASS catalogs
     - Duration: ~5-15 minutes
     - Results: 500-2000+ objects
   - ⚡ **Fast Catalog Search**: Quick search through curated object catalog
     - Uses local 1,238-object database
     - Duration: ~30-60 seconds  
     - Results: 100-200 objects

4. **Review Results**
   - Objects automatically sorted by altitude (highest first)
   - Full coordinates in both equatorial (RA/Dec) and horizontal (Alt/Az) systems
   - Magnitude and object type information
   - Source catalog identification

## 🏗️ Technical Architecture

### **Database Sources**
1. **SIMBAD** (Centre de Données astronomiques de Strasbourg)
   - Comprehensive database of astronomical objects
   - Over 10 million objects with detailed metadata
   - Cross-identifications and proper names

2. **Vizier Catalogs** (CDS Strasbourg)
   - **I/239/hip_main**: Hipparcos Main Catalog (stellar positions)
   - **I/355/gaiadr3**: Gaia Data Release 3 (latest stellar catalog)
   - **V/50/catalog**: Bright Star Catalog (Yale, named stars)
   - **II/246/out**: 2MASS All-Sky Catalog (infrared sources)

3. **NED** (NASA/IPAC Extragalactic Database)
   - Specialized database for galaxies and extragalactic objects
   - Comprehensive redshift and distance measurements

### **Sky Survey Algorithm**
- **Grid-Based Traversal**: Divides visible sky into 15° × 15° regions
- **Systematic Coverage**: Ensures complete sky coverage above minimum altitude
- **Multi-Source Querying**: Each region searched across SIMBAD + all Vizier catalogs
- **Real-Time Coordinate Transform**: Alt/Az calculations for specific location and time
- **Duplicate Removal**: 1-arcsecond precision coordinate matching
- **Progress Tracking**: Live updates via AJAX polling

### **Local Object Catalog**
**1,238 curated objects including:**
- **Messier Catalog**: M1-M110 (110 objects)
- **NGC Objects**: NGC 1-500 (500 objects)
- **IC Objects**: IC 1-200 (200 objects)
- **Caldwell Catalog**: C1-C109 (109 objects)
- **Bright Stars**: 71+ named stars (Sirius, Vega, Polaris, etc.)
- **Variable Stars**: Classic variable star designations
- **Double Stars**: Binary and multiple star systems
- **Hipparcos Stars**: HIP 1-100 (100 objects)
- **HD Stars**: HD 1-100 (100 objects)

### **Error Handling & Reliability**
- **Network Resilience**: Automatic retry logic with exponential backoff
- **Timeout Protection**: 30-second limits prevent hanging queries
- **Graceful Degradation**: Falls back to local catalog if network queries fail
- **Connection Monitoring**: Real-time status updates during network issues
- **Smart Fallback**: Comprehensive mode automatically switches to fast mode on connection problems

## 📁 Project Structure

```
ad_astra/
├── adastra_app.py              # Main Flask web application (1,997 lines)
├── app.py                      # Legacy search application (1,636 lines) 
├── object_types.py             # Object type translation module (231 lines)
├── requirements.txt            # Core Python dependencies
├── requirements-dev.txt        # Development and optional dependencies
├── install.sh                  # Automated installation script
├── start.sh                    # Quick launcher script  
├── README.md                   # This documentation
└── .claude/                    # Claude Code configuration
    └── settings.local.json
```

**Total Lines of Code**: ~3,864 lines of Python

## 🔧 System Requirements

### **Core Dependencies**
- **Flask** 3.0.0 - Web framework
- **astropy** 6.0.0 - Astronomical coordinate systems and time handling  
- **astroquery** 0.4.6 - Professional database access (SIMBAD, Vizier, NED)
- **numpy** 1.26.2 - Numerical computations and array processing
- **requests** 2.31.0 - HTTP networking
- **pytz** 2023.3 - Timezone support


## 🐛 Troubleshooting

### **Common Issues**

1. **"Please enter valid latitude and longitude coordinates"**
   - Ensure latitude is between -90 and 90
   - Ensure longitude is between -180 and 180  
   - Use decimal format (e.g., 40.7128, not 40°42'46")

2. **"Connection error. Please try again."**
   - Check internet connection
   - Verify firewall isn't blocking astronomical database access
   - Try Fast Catalog mode if Comprehensive mode fails
   - Wait and retry - databases may be temporarily overloaded

3. **Search returns no results**
   - Verify object name spelling and format
   - Try alternative designations (e.g., "M31" vs "NGC 224" vs "Andromeda")
   - Check if object exists in astronomical databases
   - Use partial names for broader searches

4. **Slow performance**
   - Use Fast Catalog mode for quicker results
   - Reduce coordinate precision requirements  
   - Increase minimum altitude to reduce result set size
   - Check network connection stability

5. **Application won't start**
   - Verify Python 3.7+ is installed
   - Install missing dependencies: `pip3 install -r requirements.txt`
   - Check port 5000 isn't already in use
   - Ensure all project files are present

## 🤝 Contributing

### **Development**
- Code was created by Claude, so any review or suggestions by someone who actually knows what they are doing would be great.

### **Code Structure**
- **Frontend**: HTML/CSS/JavaScript embedded in Flask template
- **Backend**: Python Flask with astronomical libraries
- **Database Layer**: astroquery interfaces to SIMBAD/Vizier/NED
- **Coordinate System**: astropy for all astronomical calculations

### **Standards**
- **Coordinates**: J2000.0 equatorial (RA/Dec) and local horizontal (Alt/Az)
- **Time**: UTC internally, local time display with timezone conversion
- **Magnitudes**: Visual (V) and Blue (B) when available
- **Object Types**: SIMBAD classification with plain English translation

## 🙏 Acknowledgments

### **Data Sources**
- **SIMBAD** (CDS, Strasbourg) - The fundamental astronomical object database
- **Vizier** (CDS) - Comprehensive catalog collection and access system
- **NED** (NASA/IPAC) - The premier extragalactic database
- **Gaia** (ESA) - Revolutionary stellar positions and distances
- **Hipparcos** (ESA) - Precise stellar positions and proper motions

### **Software Libraries**
- **Astropy Project** - Community-driven astronomical Python tools
- **Astroquery** - Unified interface to astronomical databases
- **Flask** - Lightweight and powerful web framework
- **NumPy** - Fundamental scientific computing library

### **Catalog Sources**
- **Messier Catalog** - Charles Messier's famous deep-sky catalog
- **NGC/IC** - John Dreyer's comprehensive nebula catalogs
- **Caldwell Catalog** - Sir Patrick Caldwell-Moore's observing catalog
- **Henry Draper Catalog** - Comprehensive stellar spectroscopic survey
- **2MASS** - Two Micron All Sky Survey infrared mapping

---

**🌌 Ready to explore the universe! Clear skies and happy observing! ✨**

*For support, questions, or contributions, please refer to the project repository or contact the development team.*
