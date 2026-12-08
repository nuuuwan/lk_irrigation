# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--08_13:02:30-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,932 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thalgahagoda — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟡 Moragaswewa — Alert; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **11** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 13:02:30 | Nakkala (Kumbukkan Oya) | 2.20 | 🟢 Normal | 0.185 | 🔺 Rising |
| 2026-12-08 13:02:26 | Holombuwa (Kelani Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-08 13:02:15 | Siyambalanduwa (Heda Oya) | 1.90 | 🟢 Normal | 0.126 | 🔺 Rising |
| 2026-12-08 13:01:31 | Moraketiya (Walawe Ganga) | 1.98 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-08 13:01:17 | Thalgahagoda (Nilwala Ganga) | 1.75 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 13:01:11 | Panadugama (Nilwala Ganga) | 5.14 | 🟡 Alert | -0.021 |  |
| 2026-12-08 13:01:00 | Weraganthota (Mahaweli Ganga) | 1.30 | 🟢 Normal | 0.515 | 🔺 Rising |
| 2026-12-08 13:00:18 | Nagalagam Street (Kelani Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-08 12:29:26 | Horowpothana (Yan Oya) | 6.94 | 🟡 Alert | 0.016 | 🔺 Rising |
| 2026-12-08 12:16:33 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-08 12:12:45 | Urawa (Nilwala Ganga) | 1.08 | 🟢 Normal | 0.041 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-08 13:01:17 | Thalgahagoda (Nilwala Ganga) | 1.75 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-08 09:06:35 | Manampitiya (Mahaweli Ganga) | 5.05 | 🟠 Minor Flood | -0.030 |  |
| 2026-12-08 12:01:29 | Moragaswewa (Deduru Oya) | 5.57 | 🟡 Alert | 0.121 | 🔺 Rising |
| 2026-12-08 12:29:26 | Horowpothana (Yan Oya) | 6.94 | 🟡 Alert | 0.016 | 🔺 Rising |
| 2026-12-08 13:01:11 | Panadugama (Nilwala Ganga) | 5.14 | 🟡 Alert | -0.021 |  |
| 2026-12-08 13:01:00 | Weraganthota (Mahaweli Ganga) | 1.30 | 🟢 Normal | 0.515 | 🔺 Rising |
| 2026-12-08 12:01:56 | Thanthirimale (Malwathu Oya) | 3.60 | 🟢 Normal | 0.253 | 🔺 Rising |
| 2026-12-08 13:02:30 | Nakkala (Kumbukkan Oya) | 2.20 | 🟢 Normal | 0.185 | 🔺 Rising |
| 2026-12-08 13:02:15 | Siyambalanduwa (Heda Oya) | 1.90 | 🟢 Normal | 0.126 | 🔺 Rising |
| 2026-12-08 12:07:25 | Katharagama (Menik Ganga) | 0.84 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-08 12:04:34 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.89 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-08 12:04:50 | Galgamuwa (Mee Oya) | 4.56 | 🟢 Normal | 0.064 | 🔺 Rising |
| 2026-12-08 12:05:30 | Kuda Oya (Kirindi Oya) | 1.72 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-08 12:12:45 | Urawa (Nilwala Ganga) | 1.08 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-08 12:03:24 | Wellawaya (Kirindi Oya) | 1.25 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-08 12:05:31 | Peradeniya (Mahaweli Ganga) | 3.46 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-08 13:01:31 | Moraketiya (Walawe Ganga) | 1.98 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-08 12:06:51 | Thanamalwila (Kirindi Oya) | 1.33 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-08 12:03:18 | Kithulgala (Kelani Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-08 12:01:43 | Yaka Wewa (Ma Oya) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-08 12:02:41 | Giriulla (Maha Oya) | 2.85 | 🟢 Normal | 0.000 |  |
| 2026-12-08 12:06:40 | Pitabeddara (Nilwala Ganga) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-08 12:05:37 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-08 13:00:18 | Nagalagam Street (Kelani Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-08 12:16:33 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-08 12:00:57 | Thaldena (Mahaweli Ganga) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-08 13:02:26 | Holombuwa (Kelani Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-08 12:02:27 | Thawalama (Gin Ganga) | 1.92 | 🟢 Normal | 0.000 |  |
| 2026-12-08 12:02:11 | Nawalapitiya (Mahaweli Ganga) | 1.36 | 🟢 Normal | -0.010 |  |
| 2026-12-08 12:06:49 | Magura (Kalu Ganga) | 1.80 | 🟢 Normal | -0.010 |  |
| 2026-12-08 12:04:55 | Rathnapura (Kalu Ganga) | 1.87 | 🟢 Normal | -0.010 |  |
| 2026-12-08 12:02:45 | Ellagawa (Kalu Ganga) | 5.35 | 🟢 Normal | -0.010 |  |
| 2026-12-08 12:09:10 | Glencourse (Kelani Ganga) | 10.61 | 🟢 Normal | -0.038 |  |
| 2026-12-08 12:05:16 | Badalgama (Maha Oya) | 3.85 | 🟢 Normal | -0.040 |  |
| 2026-12-08 12:06:17 | Baddegama (Gin Ganga) | 2.01 | 🟢 Normal | -0.046 |  |
| 2026-12-08 12:01:36 | Deraniyagala (Kelani Ganga) | 0.67 | 🟢 Normal | -0.050 |  |
| 2026-12-08 12:03:12 | Hanwella (Kelani Ganga) | 2.65 | 🟢 Normal | -0.061 |  |
| 2026-12-08 12:02:13 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | -0.062 |  |
| 2026-12-08 12:03:55 | Padiyathalawa (Maduru Oya) | 2.16 | 🟢 Normal | -0.281 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)