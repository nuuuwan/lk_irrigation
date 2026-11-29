# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--30_03:03:25-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **329,383 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Panadugama — Minor Flood; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **22** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 03:03:25 | Thanamalwila (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 03:03:11 | Dunamale (Aththanagalu Oya) | 2.58 | 🟢 Normal | 0.000 |  |
| 2026-11-30 03:03:02 | Siyambalanduwa (Heda Oya) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-11-30 03:02:39 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.051 |  |
| 2026-11-30 03:02:33 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 03:02:12 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-30 03:02:05 | Kithulgala (Kelani Ganga) | 1.46 | 🟢 Normal | -0.192 |  |
| 2026-11-30 03:02:03 | Giriulla (Maha Oya) | 1.59 | 🟢 Normal | -0.020 |  |
| 2026-11-30 03:01:45 | Pitabeddara (Nilwala Ganga) | 3.20 | 🟢 Normal | -0.116 |  |
| 2026-11-30 03:01:44 | Padiyathalawa (Maduru Oya) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-11-30 03:01:43 | Moragaswewa (Deduru Oya) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-11-30 03:01:41 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | 0.000 |  |
| 2026-11-30 03:01:33 | Wellawaya (Kirindi Oya) | 1.38 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-11-30 03:01:31 | Kuda Oya (Kirindi Oya) | 1.83 | 🟢 Normal | -0.020 |  |
| 2026-11-30 03:01:28 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.40 | 🟢 Normal | -0.051 |  |
| 2026-11-30 03:01:23 | Nakkala (Kumbukkan Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 03:00:40 | Thalgahagoda (Nilwala Ganga) | 1.42 | 🟡 Alert | 0.022 | 🔺 Rising |
| 2026-11-30 02:50:54 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | -0.051 |  |
| 2026-11-30 02:36:02 | Urawa (Nilwala Ganga) | 1.65 | 🟢 Normal | -6.000 |  |
| 2026-11-30 02:35:32 | Urawa (Nilwala Ganga) | 1.70 | 🟢 Normal | -6.000 |  |
| 2026-11-30 02:35:22 | Dunamale (Aththanagalu Oya) | 2.58 | 🟢 Normal | 0.000 |  |
| 2026-11-30 02:27:41 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.045 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 02:05:51 | Panadugama (Nilwala Ganga) | 6.11 | 🟠 Minor Flood | 0.000 |  |
| 2026-11-30 03:00:40 | Thalgahagoda (Nilwala Ganga) | 1.42 | 🟡 Alert | 0.022 | 🔺 Rising |
| 2026-11-30 01:30:25 | Thawalama (Gin Ganga) | 2.37 | 🟢 Normal | 6.411 | 🔺 Rising |
| 2026-11-30 02:10:03 | Rathnapura (Kalu Ganga) | 3.28 | 🟢 Normal | 3.113 | 🔺 Rising |
| 2026-11-30 02:03:02 | Peradeniya (Mahaweli Ganga) | 2.86 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-11-30 02:27:41 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-11-30 02:03:15 | Glencourse (Kelani Ganga) | 10.25 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-11-30 03:02:12 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-11-30 03:01:33 | Wellawaya (Kirindi Oya) | 1.38 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-11-30 02:06:17 | Holombuwa (Kelani Ganga) | 0.90 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-11-30 02:05:20 | Badalgama (Maha Oya) | 2.95 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 02:16:48 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-11-30 03:01:23 | Nakkala (Kumbukkan Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 02:01:45 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-30 03:01:41 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | 0.000 |  |
| 2026-11-30 02:11:02 | Hanwella (Kelani Ganga) | 2.05 | 🟢 Normal | 0.000 |  |
| 2026-11-30 03:01:44 | Padiyathalawa (Maduru Oya) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-11-30 03:03:02 | Siyambalanduwa (Heda Oya) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-11-30 03:03:11 | Dunamale (Aththanagalu Oya) | 2.58 | 🟢 Normal | 0.000 |  |
| 2026-11-30 03:02:33 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 03:03:25 | Thanamalwila (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 02:14:16 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | -0.009 |  |
| 2026-11-30 01:04:30 | Thaldena (Mahaweli Ganga) | 0.48 | 🟢 Normal | -0.010 |  |
| 2026-11-30 03:01:43 | Moragaswewa (Deduru Oya) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-11-30 01:02:46 | Manampitiya (Mahaweli Ganga) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:00:42 | Thanthirimale (Malwathu Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:03:03 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.011 |  |
| 2026-11-30 03:02:03 | Giriulla (Maha Oya) | 1.59 | 🟢 Normal | -0.020 |  |
| 2026-11-30 03:01:31 | Kuda Oya (Kirindi Oya) | 1.83 | 🟢 Normal | -0.020 |  |
| 2026-11-30 02:04:16 | Putupaula (Kalu Ganga) | 1.33 | 🟢 Normal | -0.032 |  |
| 2026-11-30 02:02:10 | Ellagawa (Kalu Ganga) | 6.16 | 🟢 Normal | -0.035 |  |
| 2026-11-30 01:10:56 | Magura (Kalu Ganga) | 2.89 | 🟢 Normal | -0.050 |  |
| 2026-11-30 03:02:39 | Nawalapitiya (Mahaweli Ganga) | 1.21 | 🟢 Normal | -0.051 |  |
| 2026-11-30 03:01:28 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.40 | 🟢 Normal | -0.051 |  |
| 2026-11-29 18:00:42 | Weraganthota (Mahaweli Ganga) | -2.86 | 🟢 Normal | -0.090 |  |
| 2026-11-30 03:01:45 | Pitabeddara (Nilwala Ganga) | 3.20 | 🟢 Normal | -0.116 |  |
| 2026-11-30 03:02:05 | Kithulgala (Kelani Ganga) | 1.46 | 🟢 Normal | -0.192 |  |
| 2026-11-30 02:13:26 | Baddegama (Gin Ganga) | 2.20 | 🟢 Normal | -5.538 |  |
| 2026-11-30 02:36:02 | Urawa (Nilwala Ganga) | 1.65 | 🟢 Normal | -6.000 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)