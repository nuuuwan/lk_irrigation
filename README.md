# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--15_17:04:03-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,356 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **17** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 17:04:03 | Thaldena (Mahaweli Ganga) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-12-15 17:03:55 | Glencourse (Kelani Ganga) | 10.78 | 🟢 Normal | -0.091 |  |
| 2026-12-15 17:03:37 | Kithulgala (Kelani Ganga) | 1.90 | 🟢 Normal | 0.359 | 🔺 Rising |
| 2026-12-15 17:03:26 | Siyambalanduwa (Heda Oya) | 1.21 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-15 17:03:13 | Manampitiya (Mahaweli Ganga) | 3.17 | 🟡 Alert | -0.051 |  |
| 2026-12-15 17:03:09 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-15 17:02:59 | Thanamalwila (Kirindi Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-15 17:02:32 | Baddegama (Gin Ganga) | 2.24 | 🟢 Normal | -0.010 |  |
| 2026-12-15 17:02:16 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-15 17:01:59 | Giriulla (Maha Oya) | 2.35 | 🟢 Normal | -0.100 |  |
| 2026-12-15 17:01:55 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 17:01:25 | Moragaswewa (Deduru Oya) | 3.68 | 🟢 Normal | -0.040 |  |
| 2026-12-15 17:01:21 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-15 17:01:17 | Putupaula (Kalu Ganga) | 1.04 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-15 17:01:14 | Horowpothana (Yan Oya) | 2.45 | 🟢 Normal | 0.000 |  |
| 2026-12-15 17:01:11 | Wellawaya (Kirindi Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-15 17:01:03 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 16:03:18 | Moraketiya (Walawe Ganga) | 3.06 | 🟡 Alert | -0.006 |  |
| 2026-12-15 17:03:13 | Manampitiya (Mahaweli Ganga) | 3.17 | 🟡 Alert | -0.051 |  |
| 2026-12-15 17:03:37 | Kithulgala (Kelani Ganga) | 1.90 | 🟢 Normal | 0.359 | 🔺 Rising |
| 2026-12-15 16:06:35 | Dunamale (Aththanagalu Oya) | 1.94 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-15 17:01:17 | Putupaula (Kalu Ganga) | 1.04 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-15 17:02:16 | Nawalapitiya (Mahaweli Ganga) | 1.26 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-15 17:03:09 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-15 17:03:26 | Siyambalanduwa (Heda Oya) | 1.21 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-15 16:04:01 | Deraniyagala (Kelani Ganga) | 0.83 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-15 16:01:40 | Nakkala (Kumbukkan Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-15 17:01:55 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 17:01:14 | Horowpothana (Yan Oya) | 2.45 | 🟢 Normal | 0.000 |  |
| 2026-12-15 16:08:03 | Galgamuwa (Mee Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-15 16:04:21 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-15 16:01:04 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-15 17:01:03 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-15 17:01:21 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-15 15:57:28 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 16:11:31 | Magura (Kalu Ganga) | 1.64 | 🟢 Normal | -0.009 |  |
| 2026-12-15 17:01:11 | Wellawaya (Kirindi Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-12-15 17:04:03 | Thaldena (Mahaweli Ganga) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-12-15 17:02:32 | Baddegama (Gin Ganga) | 2.24 | 🟢 Normal | -0.010 |  |
| 2026-12-15 17:02:59 | Thanamalwila (Kirindi Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-15 16:02:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.17 | 🟢 Normal | -0.011 |  |
| 2026-12-15 16:02:47 | Katharagama (Menik Ganga) | -0.01 | 🟢 Normal | -0.011 |  |
| 2026-12-15 16:06:55 | Peradeniya (Mahaweli Ganga) | 3.28 | 🟢 Normal | -0.018 |  |
| 2026-12-15 16:07:22 | Holombuwa (Kelani Ganga) | 0.92 | 🟢 Normal | -0.029 |  |
| 2026-12-15 16:02:08 | Ellagawa (Kalu Ganga) | 7.06 | 🟢 Normal | -0.030 |  |
| 2026-12-15 17:01:25 | Moragaswewa (Deduru Oya) | 3.68 | 🟢 Normal | -0.040 |  |
| 2026-12-15 16:02:47 | Urawa (Nilwala Ganga) | 1.21 | 🟢 Normal | -0.043 |  |
| 2026-12-15 16:03:56 | Thawalama (Gin Ganga) | 1.95 | 🟢 Normal | -0.057 |  |
| 2026-12-15 16:04:30 | Panadugama (Nilwala Ganga) | 4.95 | 🟢 Normal | -0.077 |  |
| 2026-12-15 17:03:55 | Glencourse (Kelani Ganga) | 10.78 | 🟢 Normal | -0.091 |  |
| 2026-12-15 17:01:59 | Giriulla (Maha Oya) | 2.35 | 🟢 Normal | -0.100 |  |
| 2026-12-15 16:07:32 | Badalgama (Maha Oya) | 3.68 | 🟢 Normal | -0.105 |  |
| 2026-12-15 16:02:59 | Weraganthota (Mahaweli Ganga) | -0.53 | 🟢 Normal | -0.127 |  |
| 2026-12-15 16:02:41 | Hanwella (Kelani Ganga) | 3.35 | 🟢 Normal | -0.133 |  |
| 2026-12-15 16:08:42 | Rathnapura (Kalu Ganga) | 3.00 | 🟢 Normal | -0.142 |  |
| 2026-12-15 14:11:35 | Pitabeddara (Nilwala Ganga) | 1.71 | 🟢 Normal | -0.227 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)