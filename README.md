# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_16:02:46-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,161 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **19** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 16:02:46 | Nakkala (Kumbukkan Oya) | 2.09 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-07 16:02:26 | Kithulgala (Kelani Ganga) | 2.05 | 🟢 Normal | -0.020 |  |
| 2026-12-07 16:02:13 | Putupaula (Kalu Ganga) | 0.92 | 🟢 Normal | -0.053 |  |
| 2026-12-07 16:02:12 | Thaldena (Mahaweli Ganga) | 1.50 | 🟢 Normal | -0.050 |  |
| 2026-12-07 16:02:07 | Glencourse (Kelani Ganga) | 11.14 | 🟢 Normal | 0.181 | 🔺 Rising |
| 2026-12-07 16:02:05 | Giriulla (Maha Oya) | 3.62 | 🟢 Normal | 0.465 | 🔺 Rising |
| 2026-12-07 16:02:05 | Norwood (Kelani Ganga) | 0.99 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-07 16:01:43 | Siyambalanduwa (Heda Oya) | 2.42 | 🟢 Normal | -0.078 |  |
| 2026-12-07 16:01:41 | Thanthirimale (Malwathu Oya) | 1.86 | 🟢 Normal | -0.030 |  |
| 2026-12-07 16:01:39 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-07 16:01:30 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.031 |  |
| 2026-12-07 16:01:14 | Yaka Wewa (Ma Oya) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-07 16:01:10 | Nawalapitiya (Mahaweli Ganga) | 1.60 | 🟢 Normal | -0.031 |  |
| 2026-12-07 16:00:50 | Padiyathalawa (Maduru Oya) | 2.18 | 🟢 Normal | 0.211 | 🔺 Rising |
| 2026-12-07 16:00:40 | Pitabeddara (Nilwala Ganga) | 1.61 | 🟢 Normal | -0.040 |  |
| 2026-12-07 16:00:33 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-07 16:00:13 | Weraganthota (Mahaweli Ganga) | 3.31 | 🟢 Normal | 0.410 | 🔺 Rising |
| 2026-12-07 15:20:07 | Urawa (Nilwala Ganga) | 1.05 | 🟢 Normal | -0.009 |  |
| 2026-12-07 15:19:52 | Panadugama (Nilwala Ganga) | 5.80 | 🟡 Alert | -0.036 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 15:09:25 | Manampitiya (Mahaweli Ganga) | 5.03 | 🟠 Minor Flood | 0.105 | 🔺 Rising |
| 2026-12-07 15:01:06 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 15:06:56 | Horowpothana (Yan Oya) | 6.17 | 🟡 Alert | 0.031 | 🔺 Rising |
| 2026-12-07 15:19:52 | Panadugama (Nilwala Ganga) | 5.80 | 🟡 Alert | -0.036 |  |
| 2026-12-07 16:02:05 | Giriulla (Maha Oya) | 3.62 | 🟢 Normal | 0.465 | 🔺 Rising |
| 2026-12-07 16:00:13 | Weraganthota (Mahaweli Ganga) | 3.31 | 🟢 Normal | 0.410 | 🔺 Rising |
| 2026-12-07 15:06:12 | Holombuwa (Kelani Ganga) | 2.94 | 🟢 Normal | 0.265 | 🔺 Rising |
| 2026-12-07 16:00:50 | Padiyathalawa (Maduru Oya) | 2.18 | 🟢 Normal | 0.211 | 🔺 Rising |
| 2026-12-07 16:02:07 | Glencourse (Kelani Ganga) | 11.14 | 🟢 Normal | 0.181 | 🔺 Rising |
| 2026-12-07 15:05:10 | Galgamuwa (Mee Oya) | 1.55 | 🟢 Normal | 0.126 | 🔺 Rising |
| 2026-12-07 15:02:23 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-07 15:01:50 | Moragaswewa (Deduru Oya) | 3.69 | 🟢 Normal | 0.045 | 🔺 Rising |
| 2026-12-07 16:02:05 | Norwood (Kelani Ganga) | 0.99 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-07 15:03:20 | Hanwella (Kelani Ganga) | 2.23 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-07 16:02:46 | Nakkala (Kumbukkan Oya) | 2.09 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-07 15:01:12 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-07 16:00:33 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-07 15:01:30 | Dunamale (Aththanagalu Oya) | 2.01 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 16:01:14 | Yaka Wewa (Ma Oya) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-07 15:02:57 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-07 15:04:05 | Badalgama (Maha Oya) | 3.40 | 🟢 Normal | 0.000 |  |
| 2026-12-07 15:20:07 | Urawa (Nilwala Ganga) | 1.05 | 🟢 Normal | -0.009 |  |
| 2026-12-07 16:01:39 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-07 15:08:50 | Rathnapura (Kalu Ganga) | 1.87 | 🟢 Normal | -0.020 |  |
| 2026-12-07 16:02:26 | Kithulgala (Kelani Ganga) | 2.05 | 🟢 Normal | -0.020 |  |
| 2026-12-07 15:02:12 | Ellagawa (Kalu Ganga) | 5.80 | 🟢 Normal | -0.020 |  |
| 2026-12-07 15:02:00 | Baddegama (Gin Ganga) | 2.63 | 🟢 Normal | -0.021 |  |
| 2026-12-07 16:01:41 | Thanthirimale (Malwathu Oya) | 1.86 | 🟢 Normal | -0.030 |  |
| 2026-12-07 15:03:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.27 | 🟢 Normal | -0.030 |  |
| 2026-12-07 16:01:30 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.031 |  |
| 2026-12-07 16:01:10 | Nawalapitiya (Mahaweli Ganga) | 1.60 | 🟢 Normal | -0.031 |  |
| 2026-12-07 15:07:47 | Magura (Kalu Ganga) | 1.99 | 🟢 Normal | -0.038 |  |
| 2026-12-07 16:00:40 | Pitabeddara (Nilwala Ganga) | 1.61 | 🟢 Normal | -0.040 |  |
| 2026-12-07 15:02:41 | Katharagama (Menik Ganga) | 0.30 | 🟢 Normal | -0.044 |  |
| 2026-12-07 15:01:52 | Deraniyagala (Kelani Ganga) | 0.98 | 🟢 Normal | -0.045 |  |
| 2026-12-07 16:02:12 | Thaldena (Mahaweli Ganga) | 1.50 | 🟢 Normal | -0.050 |  |
| 2026-12-07 16:02:13 | Putupaula (Kalu Ganga) | 0.92 | 🟢 Normal | -0.053 |  |
| 2026-12-07 15:01:10 | Peradeniya (Mahaweli Ganga) | 4.55 | 🟢 Normal | -0.056 |  |
| 2026-12-07 16:01:43 | Siyambalanduwa (Heda Oya) | 2.42 | 🟢 Normal | -0.078 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)