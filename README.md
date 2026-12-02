# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--03_04:19:54-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **332,108 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Dunamale — Alert; 🟡 Panadugama — Alert; 🟡 Magura — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 04:19:54 | Thawalama (Gin Ganga) | 2.70 | 🟢 Normal | -0.038 |  |
| 2026-12-03 04:16:11 | Putupaula (Kalu Ganga) | 1.09 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-03 04:14:42 | Magura (Kalu Ganga) | 4.05 | 🟡 Alert | -288.000 |  |
| 2026-12-03 04:14:41 | Magura (Kalu Ganga) | 4.13 | 🟡 Alert | -288.000 |  |
| 2026-12-03 04:14:40 | Magura (Kalu Ganga) | 4.25 | 🟡 Alert | -288.000 |  |
| 2026-12-03 04:11:00 | Deraniyagala (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-03 04:10:50 | Rathnapura (Kalu Ganga) | 2.57 | 🟢 Normal | -0.093 |  |
| 2026-12-03 04:07:28 | Baddegama (Gin Ganga) | 2.67 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-03 04:05:45 | Yaka Wewa (Ma Oya) | 3.20 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-03 04:05:23 | Badalgama (Maha Oya) | 3.43 | 🟢 Normal | 0.213 | 🔺 Rising |
| 2026-12-03 04:04:28 | Thaldena (Mahaweli Ganga) | 0.53 | 🟢 Normal | -0.020 |  |
| 2026-12-03 04:04:28 | Giriulla (Maha Oya) | 3.38 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-03 04:03:46 | Peradeniya (Mahaweli Ganga) | 3.11 | 🟢 Normal | -0.147 |  |
| 2026-12-03 04:03:36 | Dunamale (Aththanagalu Oya) | 3.55 | 🟡 Alert | 0.000 |  |
| 2026-12-03 04:03:29 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | -0.032 |  |
| 2026-12-03 04:03:10 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | -0.021 |  |
| 2026-12-03 04:03:07 | Thalgahagoda (Nilwala Ganga) | 1.28 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-03 04:02:43 | Horowpothana (Yan Oya) | 4.80 | 🟢 Normal | -0.029 |  |
| 2026-12-03 04:02:35 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | -0.021 |  |
| 2026-12-03 04:02:22 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 04:02:09 | Hanwella (Kelani Ganga) | 3.61 | 🟢 Normal | -0.032 |  |
| 2026-12-03 04:01:53 | Holombuwa (Kelani Ganga) | 1.06 | 🟢 Normal | -0.055 |  |
| 2026-12-03 04:01:46 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.005 |  |
| 2026-12-03 04:01:32 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-03 04:01:24 | Manampitiya (Mahaweli Ganga) | 2.05 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-03 04:01:18 | Panadugama (Nilwala Ganga) | 5.39 | 🟡 Alert | -0.053 |  |
| 2026-12-03 04:01:15 | Ellagawa (Kalu Ganga) | 6.07 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 04:01:01 | Glencourse (Kelani Ganga) | 11.45 | 🟢 Normal | -0.195 |  |
| 2026-12-03 04:00:58 | Nawalapitiya (Mahaweli Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-03 04:00:53 | Moragaswewa (Deduru Oya) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-03 04:00:48 | Siyambalanduwa (Heda Oya) | 0.71 | 🟢 Normal | -0.011 |  |
| 2026-12-03 04:00:36 | Nakkala (Kumbukkan Oya) | 0.96 | 🟢 Normal | -0.021 |  |
| 2026-12-03 04:00:32 | Wellawaya (Kirindi Oya) | 1.50 | 🟢 Normal | -0.020 |  |
| 2026-12-03 04:00:23 | Moraketiya (Walawe Ganga) | 2.45 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-03 03:59:41 | Padiyathalawa (Maduru Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-03 03:50:38 | Pitabeddara (Nilwala Ganga) | 2.75 | 🟢 Normal | -324.000 |  |
| 2026-12-03 03:50:37 | Pitabeddara (Nilwala Ganga) | 2.84 | 🟢 Normal | -324.000 |  |
| 2026-12-03 03:50:35 | Pitabeddara (Nilwala Ganga) | 2.90 | 🟢 Normal | -324.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-03 04:03:36 | Dunamale (Aththanagalu Oya) | 3.55 | 🟡 Alert | 0.000 |  |
| 2026-12-03 04:01:18 | Panadugama (Nilwala Ganga) | 5.39 | 🟡 Alert | -0.053 |  |
| 2026-12-03 04:14:42 | Magura (Kalu Ganga) | 4.05 | 🟡 Alert | -288.000 |  |
| 2026-12-03 01:04:25 | Urawa (Nilwala Ganga) | 1.68 | 🟢 Normal | 7.087 | 🔺 Rising |
| 2026-12-03 04:05:23 | Badalgama (Maha Oya) | 3.43 | 🟢 Normal | 0.213 | 🔺 Rising |
| 2026-12-03 04:01:24 | Manampitiya (Mahaweli Ganga) | 2.05 | 🟢 Normal | 0.074 | 🔺 Rising |
| 2026-12-03 04:04:28 | Giriulla (Maha Oya) | 3.38 | 🟢 Normal | 0.060 | 🔺 Rising |
| 2026-12-03 04:03:07 | Thalgahagoda (Nilwala Ganga) | 1.28 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-12-03 04:00:23 | Moraketiya (Walawe Ganga) | 2.45 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2026-12-02 18:02:44 | Weraganthota (Mahaweli Ganga) | -1.90 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-03 04:05:45 | Yaka Wewa (Ma Oya) | 3.20 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-03 04:07:28 | Baddegama (Gin Ganga) | 2.67 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-03 04:01:15 | Ellagawa (Kalu Ganga) | 6.07 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-03 04:16:11 | Putupaula (Kalu Ganga) | 1.09 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-03 04:01:32 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.005 | 🔺 Rising |
| 2026-12-03 04:01:46 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.005 |  |
| 2026-12-03 04:00:53 | Moragaswewa (Deduru Oya) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-03 04:00:58 | Nawalapitiya (Mahaweli Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-02 18:09:41 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.000 |  |
| 2026-12-03 04:11:00 | Deraniyagala (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-03 03:59:41 | Padiyathalawa (Maduru Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-03 04:02:22 | Katharagama (Menik Ganga) | 0.32 | 🟢 Normal | 0.000 |  |
| 2026-12-03 04:00:48 | Siyambalanduwa (Heda Oya) | 0.71 | 🟢 Normal | -0.011 |  |
| 2026-12-03 04:04:28 | Thaldena (Mahaweli Ganga) | 0.53 | 🟢 Normal | -0.020 |  |
| 2026-12-03 04:00:32 | Wellawaya (Kirindi Oya) | 1.50 | 🟢 Normal | -0.020 |  |
| 2026-12-03 04:00:36 | Nakkala (Kumbukkan Oya) | 0.96 | 🟢 Normal | -0.021 |  |
| 2026-12-03 04:02:35 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | -0.021 |  |
| 2026-12-03 04:03:10 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | -0.021 |  |
| 2026-12-03 02:01:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.90 | 🟢 Normal | -0.022 |  |
| 2026-12-03 04:02:43 | Horowpothana (Yan Oya) | 4.80 | 🟢 Normal | -0.029 |  |
| 2026-12-03 04:03:29 | Nagalagam Street (Kelani Ganga) | 0.64 | 🟢 Normal | -0.032 |  |
| 2026-12-03 04:02:09 | Hanwella (Kelani Ganga) | 3.61 | 🟢 Normal | -0.032 |  |
| 2026-12-02 18:09:59 | Thanthirimale (Malwathu Oya) | 1.50 | 🟢 Normal | -0.035 |  |
| 2026-12-03 04:19:54 | Thawalama (Gin Ganga) | 2.70 | 🟢 Normal | -0.038 |  |
| 2026-12-03 04:01:53 | Holombuwa (Kelani Ganga) | 1.06 | 🟢 Normal | -0.055 |  |
| 2026-12-03 04:10:50 | Rathnapura (Kalu Ganga) | 2.57 | 🟢 Normal | -0.093 |  |
| 2026-12-03 04:03:46 | Peradeniya (Mahaweli Ganga) | 3.11 | 🟢 Normal | -0.147 |  |
| 2026-12-03 04:01:01 | Glencourse (Kelani Ganga) | 11.45 | 🟢 Normal | -0.195 |  |
| 2026-12-03 03:50:38 | Pitabeddara (Nilwala Ganga) | 2.75 | 🟢 Normal | -324.000 |  |

## River Water Level Charts by Station

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)