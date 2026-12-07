# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_09:12:23-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,907 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Panadugama — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟡 Thalgahagoda — Alert; 🟡 Horowpothana — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 09:12:23 | Panadugama (Nilwala Ganga) | 6.04 | 🟠 Minor Flood | -0.040 |  |
| 2026-12-07 09:10:40 | Horowpothana (Yan Oya) | 6.10 | 🟡 Alert | 0.000 |  |
| 2026-12-07 09:09:00 | Moraketiya (Walawe Ganga) | 1.93 | 🟢 Normal | 0.000 |  |
| 2026-12-07 09:08:32 | Padiyathalawa (Maduru Oya) | 2.50 | 🟢 Normal | -0.092 |  |
| 2026-12-07 09:08:04 | Peradeniya (Mahaweli Ganga) | 4.57 | 🟢 Normal | 0.000 |  |
| 2026-12-07 09:08:01 | Manampitiya (Mahaweli Ganga) | 4.43 | 🟠 Minor Flood | -0.199 |  |
| 2026-12-07 09:07:26 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-07 09:07:19 | Holombuwa (Kelani Ganga) | 1.08 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-07 09:06:50 | Glencourse (Kelani Ganga) | 10.40 | 🟢 Normal | -0.064 |  |
| 2026-12-07 09:06:49 | Thaldena (Mahaweli Ganga) | 1.52 | 🟢 Normal | -0.057 |  |
| 2026-12-07 09:06:34 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-07 09:06:02 | Galgamuwa (Mee Oya) | 1.28 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-07 09:05:32 | Badalgama (Maha Oya) | 3.67 | 🟢 Normal | -0.105 |  |
| 2026-12-07 09:05:18 | Magura (Kalu Ganga) | 2.15 | 🟢 Normal | -0.023 |  |
| 2026-12-07 09:05:04 | Katharagama (Menik Ganga) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-07 09:04:17 | Deraniyagala (Kelani Ganga) | 0.90 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-07 09:04:11 | Thalgahagoda (Nilwala Ganga) | 1.67 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-07 09:03:55 | Weraganthota (Mahaweli Ganga) | 2.05 | 🟢 Normal | 0.638 | 🔺 Rising |
| 2026-12-07 09:03:55 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-07 09:03:49 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-07 09:03:43 | Kithulgala (Kelani Ganga) | 2.12 | 🟢 Normal | 0.299 | 🔺 Rising |
| 2026-12-07 09:03:07 | Hanwella (Kelani Ganga) | 2.36 | 🟢 Normal | -0.062 |  |
| 2026-12-07 09:03:04 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.40 | 🟢 Normal | 0.000 |  |
| 2026-12-07 09:02:48 | Siyambalanduwa (Heda Oya) | 3.71 | 🟢 Normal | -0.154 |  |
| 2026-12-07 09:02:46 | Urawa (Nilwala Ganga) | 1.11 | 🟢 Normal | -0.013 |  |
| 2026-12-07 09:02:35 | Ellagawa (Kalu Ganga) | 6.01 | 🟢 Normal | 1.033 | 🔺 Rising |
| 2026-12-07 09:02:29 | Thawalama (Gin Ganga) | 2.25 | 🟢 Normal | -0.162 |  |
| 2026-12-07 09:02:23 | Giriulla (Maha Oya) | 2.45 | 🟢 Normal | -0.060 |  |
| 2026-12-07 09:02:11 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-07 09:01:57 | Nakkala (Kumbukkan Oya) | 2.30 | 🟢 Normal | -0.021 |  |
| 2026-12-07 09:01:53 | Moragaswewa (Deduru Oya) | 3.76 | 🟢 Normal | -0.040 |  |
| 2026-12-07 09:01:32 | Yaka Wewa (Ma Oya) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-07 09:01:21 | Nawalapitiya (Mahaweli Ganga) | 1.95 | 🟢 Normal | -0.051 |  |
| 2026-12-07 09:01:20 | Peradeniya (Mahaweli Ganga) | 4.57 | 🟢 Normal | 0.000 |  |
| 2026-12-07 09:01:16 | Pitabeddara (Nilwala Ganga) | 1.95 | 🟢 Normal | -0.050 |  |
| 2026-12-07 09:01:16 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-07 09:01:11 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-07 09:00:44 | Putupaula (Kalu Ganga) | 0.85 | 🟢 Normal | -0.011 |  |
| 2026-12-07 09:00:30 | Thanthirimale (Malwathu Oya) | 2.00 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 09:12:23 | Panadugama (Nilwala Ganga) | 6.04 | 🟠 Minor Flood | -0.040 |  |
| 2026-12-07 09:08:01 | Manampitiya (Mahaweli Ganga) | 4.43 | 🟠 Minor Flood | -0.199 |  |
| 2026-12-07 09:04:11 | Thalgahagoda (Nilwala Ganga) | 1.67 | 🟡 Alert | 0.020 | 🔺 Rising |
| 2026-12-07 09:10:40 | Horowpothana (Yan Oya) | 6.10 | 🟡 Alert | 0.000 |  |
| 2026-12-07 09:02:35 | Ellagawa (Kalu Ganga) | 6.01 | 🟢 Normal | 1.033 | 🔺 Rising |
| 2026-12-07 09:03:55 | Weraganthota (Mahaweli Ganga) | 2.05 | 🟢 Normal | 0.638 | 🔺 Rising |
| 2026-12-07 09:03:43 | Kithulgala (Kelani Ganga) | 2.12 | 🟢 Normal | 0.299 | 🔺 Rising |
| 2026-12-07 09:06:02 | Galgamuwa (Mee Oya) | 1.28 | 🟢 Normal | 0.080 | 🔺 Rising |
| 2026-12-07 09:04:17 | Deraniyagala (Kelani Ganga) | 0.90 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-07 09:07:26 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-07 09:07:19 | Holombuwa (Kelani Ganga) | 1.08 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-07 09:01:32 | Yaka Wewa (Ma Oya) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-07 09:02:11 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-07 09:01:11 | Baddegama (Gin Ganga) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-07 09:01:16 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-07 09:09:00 | Moraketiya (Walawe Ganga) | 1.93 | 🟢 Normal | 0.000 |  |
| 2026-12-07 09:06:34 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-07 09:05:04 | Katharagama (Menik Ganga) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-07 09:08:04 | Peradeniya (Mahaweli Ganga) | 4.57 | 🟢 Normal | 0.000 |  |
| 2026-12-07 09:03:55 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-07 09:03:04 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.40 | 🟢 Normal | 0.000 |  |
| 2026-12-07 09:03:49 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | -0.010 |  |
| 2026-12-07 09:00:30 | Thanthirimale (Malwathu Oya) | 2.00 | 🟢 Normal | -0.010 |  |
| 2026-12-07 09:00:44 | Putupaula (Kalu Ganga) | 0.85 | 🟢 Normal | -0.011 |  |
| 2026-12-07 09:02:46 | Urawa (Nilwala Ganga) | 1.11 | 🟢 Normal | -0.013 |  |
| 2026-12-07 09:01:57 | Nakkala (Kumbukkan Oya) | 2.30 | 🟢 Normal | -0.021 |  |
| 2026-12-07 09:05:18 | Magura (Kalu Ganga) | 2.15 | 🟢 Normal | -0.023 |  |
| 2026-12-07 09:01:53 | Moragaswewa (Deduru Oya) | 3.76 | 🟢 Normal | -0.040 |  |
| 2026-12-07 08:06:13 | Rathnapura (Kalu Ganga) | 2.03 | 🟢 Normal | -0.047 |  |
| 2026-12-07 09:01:16 | Pitabeddara (Nilwala Ganga) | 1.95 | 🟢 Normal | -0.050 |  |
| 2026-12-07 09:01:21 | Nawalapitiya (Mahaweli Ganga) | 1.95 | 🟢 Normal | -0.051 |  |
| 2026-12-07 09:06:49 | Thaldena (Mahaweli Ganga) | 1.52 | 🟢 Normal | -0.057 |  |
| 2026-12-07 09:02:23 | Giriulla (Maha Oya) | 2.45 | 🟢 Normal | -0.060 |  |
| 2026-12-07 09:03:07 | Hanwella (Kelani Ganga) | 2.36 | 🟢 Normal | -0.062 |  |
| 2026-12-07 09:06:50 | Glencourse (Kelani Ganga) | 10.40 | 🟢 Normal | -0.064 |  |
| 2026-12-07 09:08:32 | Padiyathalawa (Maduru Oya) | 2.50 | 🟢 Normal | -0.092 |  |
| 2026-12-07 09:05:32 | Badalgama (Maha Oya) | 3.67 | 🟢 Normal | -0.105 |  |
| 2026-12-07 09:02:48 | Siyambalanduwa (Heda Oya) | 3.71 | 🟢 Normal | -0.154 |  |
| 2026-12-07 09:02:29 | Thawalama (Gin Ganga) | 2.25 | 🟢 Normal | -0.162 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)