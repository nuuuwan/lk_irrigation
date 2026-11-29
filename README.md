# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--30_02:27:41-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **329,362 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Panadugama — Minor Flood; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **31** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 02:27:41 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-11-30 02:20:30 | Pitabeddara (Nilwala Ganga) | 3.28 | 🟢 Normal | -0.114 |  |
| 2026-11-30 02:16:48 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-11-30 02:14:16 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | -0.009 |  |
| 2026-11-30 02:13:26 | Baddegama (Gin Ganga) | 2.20 | 🟢 Normal | -5.538 |  |
| 2026-11-30 02:13:00 | Baddegama (Gin Ganga) | 2.24 | 🟢 Normal | -5.538 |  |
| 2026-11-30 02:11:02 | Hanwella (Kelani Ganga) | 2.05 | 🟢 Normal | 0.000 |  |
| 2026-11-30 02:10:03 | Rathnapura (Kalu Ganga) | 3.28 | 🟢 Normal | 3.113 | 🔺 Rising |
| 2026-11-30 02:07:07 | Thanamalwila (Kirindi Oya) | 1.56 | 🟢 Normal | -0.009 |  |
| 2026-11-30 02:06:17 | Holombuwa (Kelani Ganga) | 0.90 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-11-30 02:05:51 | Panadugama (Nilwala Ganga) | 6.11 | 🟠 Minor Flood | 0.000 |  |
| 2026-11-30 02:05:20 | Badalgama (Maha Oya) | 2.95 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 02:05:14 | Thalgahagoda (Nilwala Ganga) | 1.40 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-11-30 02:04:16 | Putupaula (Kalu Ganga) | 1.33 | 🟢 Normal | -0.032 |  |
| 2026-11-30 02:03:52 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 02:03:28 | Siyambalanduwa (Heda Oya) | 0.66 | 🟢 Normal | -0.010 |  |
| 2026-11-30 02:03:15 | Glencourse (Kelani Ganga) | 10.25 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-11-30 02:03:02 | Peradeniya (Mahaweli Ganga) | 2.86 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-11-30 02:03:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.45 | 🟢 Normal | -0.025 |  |
| 2026-11-30 02:02:40 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.159 |  |
| 2026-11-30 02:02:24 | Wellawaya (Kirindi Oya) | 1.36 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-11-30 02:02:10 | Ellagawa (Kalu Ganga) | 6.16 | 🟢 Normal | -0.035 |  |
| 2026-11-30 02:01:45 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-30 02:01:43 | Kuda Oya (Kirindi Oya) | 1.85 | 🟢 Normal | -0.010 |  |
| 2026-11-30 02:01:31 | Padiyathalawa (Maduru Oya) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-11-30 02:01:29 | Giriulla (Maha Oya) | 1.61 | 🟢 Normal | -0.021 |  |
| 2026-11-30 02:01:24 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-11-30 02:00:39 | Moragaswewa (Deduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-11-30 02:00:09 | Nakkala (Kumbukkan Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 01:48:06 | Panadugama (Nilwala Ganga) | 6.11 | 🟠 Minor Flood | 0.000 |  |
| 2026-11-30 01:45:19 | Hanwella (Kelani Ganga) | 2.05 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 02:05:51 | Panadugama (Nilwala Ganga) | 6.11 | 🟠 Minor Flood | 0.000 |  |
| 2026-11-30 02:05:14 | Thalgahagoda (Nilwala Ganga) | 1.40 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-11-30 01:30:25 | Thawalama (Gin Ganga) | 2.37 | 🟢 Normal | 6.411 | 🔺 Rising |
| 2026-11-30 02:10:03 | Rathnapura (Kalu Ganga) | 3.28 | 🟢 Normal | 3.113 | 🔺 Rising |
| 2026-11-30 02:03:02 | Peradeniya (Mahaweli Ganga) | 2.86 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-11-30 02:27:41 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-11-30 02:02:24 | Wellawaya (Kirindi Oya) | 1.36 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-11-30 02:03:15 | Glencourse (Kelani Ganga) | 10.25 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-11-30 02:06:17 | Holombuwa (Kelani Ganga) | 0.90 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-11-30 02:05:20 | Badalgama (Maha Oya) | 2.95 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-11-30 02:16:48 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-11-30 02:01:24 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-11-30 02:00:09 | Nakkala (Kumbukkan Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 02:00:39 | Moragaswewa (Deduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-11-30 02:01:45 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-30 01:00:52 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | 0.000 |  |
| 2026-11-30 02:11:02 | Hanwella (Kelani Ganga) | 2.05 | 🟢 Normal | 0.000 |  |
| 2026-11-30 02:01:31 | Padiyathalawa (Maduru Oya) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-11-30 01:03:34 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-11-30 00:02:39 | Dunamale (Aththanagalu Oya) | 2.58 | 🟢 Normal | 0.000 |  |
| 2026-11-30 02:03:52 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 02:14:16 | Deraniyagala (Kelani Ganga) | 0.75 | 🟢 Normal | -0.009 |  |
| 2026-11-30 02:07:07 | Thanamalwila (Kirindi Oya) | 1.56 | 🟢 Normal | -0.009 |  |
| 2026-11-30 01:04:30 | Thaldena (Mahaweli Ganga) | 0.48 | 🟢 Normal | -0.010 |  |
| 2026-11-30 01:02:46 | Manampitiya (Mahaweli Ganga) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-11-30 02:01:43 | Kuda Oya (Kirindi Oya) | 1.85 | 🟢 Normal | -0.010 |  |
| 2026-11-30 02:03:28 | Siyambalanduwa (Heda Oya) | 0.66 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:00:42 | Thanthirimale (Malwathu Oya) | 1.32 | 🟢 Normal | -0.010 |  |
| 2026-11-29 18:03:03 | Galgamuwa (Mee Oya) | 0.21 | 🟢 Normal | -0.011 |  |
| 2026-11-30 02:01:29 | Giriulla (Maha Oya) | 1.61 | 🟢 Normal | -0.021 |  |
| 2026-11-30 02:03:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.45 | 🟢 Normal | -0.025 |  |
| 2026-11-30 02:04:16 | Putupaula (Kalu Ganga) | 1.33 | 🟢 Normal | -0.032 |  |
| 2026-11-30 02:02:10 | Ellagawa (Kalu Ganga) | 6.16 | 🟢 Normal | -0.035 |  |
| 2026-11-30 01:10:56 | Magura (Kalu Ganga) | 2.89 | 🟢 Normal | -0.050 |  |
| 2026-11-29 18:00:42 | Weraganthota (Mahaweli Ganga) | -2.86 | 🟢 Normal | -0.090 |  |
| 2026-11-30 02:20:30 | Pitabeddara (Nilwala Ganga) | 3.28 | 🟢 Normal | -0.114 |  |
| 2026-11-30 00:15:27 | Urawa (Nilwala Ganga) | 1.82 | 🟢 Normal | -0.136 |  |
| 2026-11-30 02:02:40 | Kithulgala (Kelani Ganga) | 1.65 | 🟢 Normal | -0.159 |  |
| 2026-11-30 02:13:26 | Baddegama (Gin Ganga) | 2.20 | 🟢 Normal | -5.538 |  |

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

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)