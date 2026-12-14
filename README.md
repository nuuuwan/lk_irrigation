# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--15_03:26:48-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,840 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Urawa — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 03:26:48 | Ellagawa (Kalu Ganga) | 5.70 | 🟢 Normal | 0.141 | 🔺 Rising |
| 2026-12-15 03:26:35 | Rathnapura (Kalu Ganga) | 4.00 | 🟢 Normal | 0.183 | 🔺 Rising |
| 2026-12-15 03:24:56 | Magura (Kalu Ganga) | 1.87 | 🟢 Normal | -0.009 |  |
| 2026-12-15 03:21:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.00 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-15 03:19:26 | Baddegama (Gin Ganga) | 2.28 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-15 03:19:08 | Pitabeddara (Nilwala Ganga) | 3.68 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-15 03:16:50 | Panadugama (Nilwala Ganga) | 4.61 | 🟢 Normal | 0.642 | 🔺 Rising |
| 2026-12-15 03:13:19 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-15 03:13:08 | Dunamale (Aththanagalu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-15 03:11:32 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-15 03:10:16 | Kuda Oya (Kirindi Oya) | 2.19 | 🟢 Normal | -132.000 |  |
| 2026-12-15 03:10:13 | Kuda Oya (Kirindi Oya) | 2.30 | 🟢 Normal | -132.000 |  |
| 2026-12-15 03:09:57 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-15 03:09:46 | Deraniyagala (Kelani Ganga) | 2.21 | 🟢 Normal | -0.205 |  |
| 2026-12-15 03:09:29 | Urawa (Nilwala Ganga) | 3.62 | 🟡 Alert | -0.385 |  |
| 2026-12-15 03:08:38 | Thanamalwila (Kirindi Oya) | 2.41 | 🟢 Normal | 0.431 | 🔺 Rising |
| 2026-12-15 03:08:04 | Glencourse (Kelani Ganga) | 12.57 | 🟢 Normal | 0.470 | 🔺 Rising |
| 2026-12-15 03:07:57 | Holombuwa (Kelani Ganga) | 1.57 | 🟢 Normal | -0.199 |  |
| 2026-12-15 03:05:33 | Hanwella (Kelani Ganga) | 2.60 | 🟢 Normal | 0.171 | 🔺 Rising |
| 2026-12-15 03:05:05 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-15 03:04:56 | Putupaula (Kalu Ganga) | 0.71 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-15 03:04:45 | Manampitiya (Mahaweli Ganga) | 3.14 | 🟡 Alert | -0.020 |  |
| 2026-12-15 03:04:33 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2026-12-15 03:04:12 | Badalgama (Maha Oya) | 3.16 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-15 03:04:05 | Nawalapitiya (Mahaweli Ganga) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-15 03:03:39 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | -0.031 |  |
| 2026-12-15 03:03:31 | Nakkala (Kumbukkan Oya) | 1.70 | 🟢 Normal | -0.144 |  |
| 2026-12-15 03:03:24 | Moragaswewa (Deduru Oya) | 3.88 | 🟢 Normal | 0.000 |  |
| 2026-12-15 03:03:18 | Peradeniya (Mahaweli Ganga) | 3.51 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 03:03:14 | Giriulla (Maha Oya) | 3.48 | 🟢 Normal | 0.968 | 🔺 Rising |
| 2026-12-15 03:02:52 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-15 03:02:32 | Wellawaya (Kirindi Oya) | 1.80 | 🟢 Normal | -7.500 |  |
| 2026-12-15 03:02:24 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | -0.202 |  |
| 2026-12-15 03:02:08 | Wellawaya (Kirindi Oya) | 1.85 | 🟢 Normal | -7.500 |  |
| 2026-12-15 03:01:58 | Thawalama (Gin Ganga) | 1.72 | 🟢 Normal | -0.020 |  |
| 2026-12-15 03:00:44 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-15 03:00:33 | Thaldena (Mahaweli Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-15 03:00:08 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 03:04:45 | Manampitiya (Mahaweli Ganga) | 3.14 | 🟡 Alert | -0.020 |  |
| 2026-12-15 03:09:29 | Urawa (Nilwala Ganga) | 3.62 | 🟡 Alert | -0.385 |  |
| 2026-12-15 03:03:14 | Giriulla (Maha Oya) | 3.48 | 🟢 Normal | 0.968 | 🔺 Rising |
| 2026-12-15 03:16:50 | Panadugama (Nilwala Ganga) | 4.61 | 🟢 Normal | 0.642 | 🔺 Rising |
| 2026-12-15 03:08:04 | Glencourse (Kelani Ganga) | 12.57 | 🟢 Normal | 0.470 | 🔺 Rising |
| 2026-12-15 03:08:38 | Thanamalwila (Kirindi Oya) | 2.41 | 🟢 Normal | 0.431 | 🔺 Rising |
| 2026-12-15 03:26:35 | Rathnapura (Kalu Ganga) | 4.00 | 🟢 Normal | 0.183 | 🔺 Rising |
| 2026-12-15 03:05:33 | Hanwella (Kelani Ganga) | 2.60 | 🟢 Normal | 0.171 | 🔺 Rising |
| 2026-12-15 03:26:48 | Ellagawa (Kalu Ganga) | 5.70 | 🟢 Normal | 0.141 | 🔺 Rising |
| 2026-12-15 03:09:57 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-14 18:02:01 | Weraganthota (Mahaweli Ganga) | -0.72 | 🟢 Normal | 0.081 | 🔺 Rising |
| 2026-12-15 03:19:08 | Pitabeddara (Nilwala Ganga) | 3.68 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-15 03:04:56 | Putupaula (Kalu Ganga) | 0.71 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-15 03:21:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.00 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-15 03:04:12 | Badalgama (Maha Oya) | 3.16 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-15 03:05:05 | Siyambalanduwa (Heda Oya) | 1.12 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-15 03:19:26 | Baddegama (Gin Ganga) | 2.28 | 🟢 Normal | 0.017 | 🔺 Rising |
| 2026-12-15 03:00:44 | Thalgahagoda (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-15 03:03:18 | Peradeniya (Mahaweli Ganga) | 3.51 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 03:03:24 | Moragaswewa (Deduru Oya) | 3.88 | 🟢 Normal | 0.000 |  |
| 2026-12-15 03:02:52 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-15 03:04:33 | Horowpothana (Yan Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2026-12-14 18:04:34 | Galgamuwa (Mee Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-15 03:11:32 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-15 03:13:19 | Padiyathalawa (Maduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-15 03:00:08 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-15 03:13:08 | Dunamale (Aththanagalu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-14 18:01:49 | Thanthirimale (Malwathu Oya) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-15 03:24:56 | Magura (Kalu Ganga) | 1.87 | 🟢 Normal | -0.009 |  |
| 2026-12-15 03:04:05 | Nawalapitiya (Mahaweli Ganga) | 1.33 | 🟢 Normal | -0.010 |  |
| 2026-12-15 03:00:33 | Thaldena (Mahaweli Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-15 03:01:58 | Thawalama (Gin Ganga) | 1.72 | 🟢 Normal | -0.020 |  |
| 2026-12-15 03:03:39 | Katharagama (Menik Ganga) | 0.20 | 🟢 Normal | -0.031 |  |
| 2026-12-15 03:03:31 | Nakkala (Kumbukkan Oya) | 1.70 | 🟢 Normal | -0.144 |  |
| 2026-12-15 03:07:57 | Holombuwa (Kelani Ganga) | 1.57 | 🟢 Normal | -0.199 |  |
| 2026-12-15 03:02:24 | Kithulgala (Kelani Ganga) | 1.85 | 🟢 Normal | -0.202 |  |
| 2026-12-15 03:09:46 | Deraniyagala (Kelani Ganga) | 2.21 | 🟢 Normal | -0.205 |  |
| 2026-12-15 03:02:32 | Wellawaya (Kirindi Oya) | 1.80 | 🟢 Normal | -7.500 |  |
| 2026-12-15 03:10:16 | Kuda Oya (Kirindi Oya) | 2.19 | 🟢 Normal | -132.000 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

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

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)