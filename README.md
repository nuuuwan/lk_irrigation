# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--04_16:32:28-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **333,474 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Kalawellawa (Millakanda) — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 16:32:28 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.000 |  |
| 2026-12-04 16:17:45 | Baddegama (Gin Ganga) | 3.00 | 🟢 Normal | 0.000 |  |
| 2026-12-04 16:11:36 | Galgamuwa (Mee Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-04 16:10:57 | Urawa (Nilwala Ganga) | 0.95 | 🟢 Normal | -0.009 |  |
| 2026-12-04 16:10:39 | Thawalama (Gin Ganga) | 2.29 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-04 16:07:24 | Magura (Kalu Ganga) | 4.75 | 🟡 Alert | -0.087 |  |
| 2026-12-04 16:07:20 | Peradeniya (Mahaweli Ganga) | 2.37 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 16:07:00 | Kithulgala (Kelani Ganga) | 1.74 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-04 16:06:45 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.031 |  |
| 2026-12-04 16:06:43 | Thaldena (Mahaweli Ganga) | 0.70 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-04 16:06:20 | Katharagama (Menik Ganga) | -0.07 | 🟢 Normal | 0.000 |  |
| 2026-12-04 16:05:34 | Holombuwa (Kelani Ganga) | 0.74 | 🟢 Normal | -0.010 |  |
| 2026-12-04 16:04:51 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.095 | 🔺 Rising |
| 2026-12-04 16:04:50 | Putupaula (Kalu Ganga) | 1.26 | 🟢 Normal | -0.039 |  |
| 2026-12-04 16:04:43 | Badalgama (Maha Oya) | 3.02 | 🟢 Normal | -0.030 |  |
| 2026-12-04 16:04:39 | Manampitiya (Mahaweli Ganga) | 1.92 | 🟢 Normal | -0.069 |  |
| 2026-12-04 16:04:22 | Giriulla (Maha Oya) | 1.70 | 🟢 Normal | -0.029 |  |
| 2026-12-04 16:04:22 | Ellagawa (Kalu Ganga) | 5.53 | 🟢 Normal | -0.011 |  |
| 2026-12-04 16:04:15 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | -0.010 |  |
| 2026-12-04 16:04:05 | Rathnapura (Kalu Ganga) | 1.73 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 16:03:23 | Hanwella (Kelani Ganga) | 2.33 | 🟢 Normal | -0.040 |  |
| 2026-12-04 16:03:00 | Dunamale (Aththanagalu Oya) | 2.56 | 🟢 Normal | -0.061 |  |
| 2026-12-04 16:02:51 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-04 16:02:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.13 | 🟡 Alert | -0.021 |  |
| 2026-12-04 16:02:23 | Horowpothana (Yan Oya) | 3.76 | 🟢 Normal | 0.000 |  |
| 2026-12-04 16:02:16 | Siyambalanduwa (Heda Oya) | 0.95 | 🟢 Normal | -0.010 |  |
| 2026-12-04 16:02:15 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-04 16:01:59 | Yaka Wewa (Ma Oya) | 0.88 | 🟢 Normal | -0.020 |  |
| 2026-12-04 16:01:51 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | -0.020 |  |
| 2026-12-04 16:01:33 | Weraganthota (Mahaweli Ganga) | -2.07 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-04 16:01:30 | Glencourse (Kelani Ganga) | 10.13 | 🟢 Normal | -0.138 |  |
| 2026-12-04 16:01:28 | Moragaswewa (Deduru Oya) | 2.23 | 🟢 Normal | 0.123 | 🔺 Rising |
| 2026-12-04 16:01:20 | Kuda Oya (Kirindi Oya) | 1.61 | 🟢 Normal | -0.010 |  |
| 2026-12-04 16:01:18 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-04 16:01:10 | Wellawaya (Kirindi Oya) | 1.17 | 🟢 Normal | -0.030 |  |
| 2026-12-04 16:01:04 | Thanthirimale (Malwathu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-04 16:00:52 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-04 16:00:34 | Pitabeddara (Nilwala Ganga) | 1.75 | 🟢 Normal | 0.348 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-04 16:32:28 | Thalgahagoda (Nilwala Ganga) | 1.55 | 🟡 Alert | 0.000 |  |
| 2026-12-04 16:02:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 5.13 | 🟡 Alert | -0.021 |  |
| 2026-12-04 16:07:24 | Magura (Kalu Ganga) | 4.75 | 🟡 Alert | -0.087 |  |
| 2026-12-04 16:00:34 | Pitabeddara (Nilwala Ganga) | 1.75 | 🟢 Normal | 0.348 | 🔺 Rising |
| 2026-12-04 16:01:28 | Moragaswewa (Deduru Oya) | 2.23 | 🟢 Normal | 0.123 | 🔺 Rising |
| 2026-12-04 16:04:51 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.095 | 🔺 Rising |
| 2026-12-04 16:01:33 | Weraganthota (Mahaweli Ganga) | -2.07 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-04 16:06:43 | Thaldena (Mahaweli Ganga) | 0.70 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-04 16:02:51 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-04 16:10:39 | Thawalama (Gin Ganga) | 2.29 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-04 16:07:00 | Kithulgala (Kelani Ganga) | 1.74 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-04 16:04:05 | Rathnapura (Kalu Ganga) | 1.73 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 16:07:20 | Peradeniya (Mahaweli Ganga) | 2.37 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-04 16:02:23 | Horowpothana (Yan Oya) | 3.76 | 🟢 Normal | 0.000 |  |
| 2026-12-04 16:11:36 | Galgamuwa (Mee Oya) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-04 16:17:45 | Baddegama (Gin Ganga) | 3.00 | 🟢 Normal | 0.000 |  |
| 2026-12-04 16:00:52 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-04 16:06:20 | Katharagama (Menik Ganga) | -0.07 | 🟢 Normal | 0.000 |  |
| 2026-12-04 16:01:04 | Thanthirimale (Malwathu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-04 16:01:18 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-04 16:10:57 | Urawa (Nilwala Ganga) | 0.95 | 🟢 Normal | -0.009 |  |
| 2026-12-04 16:02:15 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-04 16:04:15 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | -0.010 |  |
| 2026-12-04 16:01:20 | Kuda Oya (Kirindi Oya) | 1.61 | 🟢 Normal | -0.010 |  |
| 2026-12-04 16:02:16 | Siyambalanduwa (Heda Oya) | 0.95 | 🟢 Normal | -0.010 |  |
| 2026-12-04 16:05:34 | Holombuwa (Kelani Ganga) | 0.74 | 🟢 Normal | -0.010 |  |
| 2026-12-04 16:04:22 | Ellagawa (Kalu Ganga) | 5.53 | 🟢 Normal | -0.011 |  |
| 2026-12-04 15:04:01 | Panadugama (Nilwala Ganga) | 4.95 | 🟢 Normal | -0.015 |  |
| 2026-12-04 16:01:59 | Yaka Wewa (Ma Oya) | 0.88 | 🟢 Normal | -0.020 |  |
| 2026-12-04 16:01:51 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | -0.020 |  |
| 2026-12-04 16:04:22 | Giriulla (Maha Oya) | 1.70 | 🟢 Normal | -0.029 |  |
| 2026-12-04 16:01:10 | Wellawaya (Kirindi Oya) | 1.17 | 🟢 Normal | -0.030 |  |
| 2026-12-04 16:04:43 | Badalgama (Maha Oya) | 3.02 | 🟢 Normal | -0.030 |  |
| 2026-12-04 16:06:45 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.031 |  |
| 2026-12-04 16:04:50 | Putupaula (Kalu Ganga) | 1.26 | 🟢 Normal | -0.039 |  |
| 2026-12-04 16:03:23 | Hanwella (Kelani Ganga) | 2.33 | 🟢 Normal | -0.040 |  |
| 2026-12-04 16:03:00 | Dunamale (Aththanagalu Oya) | 2.56 | 🟢 Normal | -0.061 |  |
| 2026-12-04 16:04:39 | Manampitiya (Mahaweli Ganga) | 1.92 | 🟢 Normal | -0.069 |  |
| 2026-12-04 16:01:30 | Glencourse (Kelani Ganga) | 10.13 | 🟢 Normal | -0.138 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)