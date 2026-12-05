# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_01:19:45-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,695 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **30** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 01:19:45 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | 0.000 |  |
| 2026-12-06 01:18:50 | Baddegama (Gin Ganga) | 2.46 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-06 01:18:03 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.048 |  |
| 2026-12-06 01:16:09 | Rathnapura (Kalu Ganga) | 1.56 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-06 01:14:18 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | -0.009 |  |
| 2026-12-06 01:13:29 | Putupaula (Kalu Ganga) | 1.22 | 🟢 Normal | -0.018 |  |
| 2026-12-06 01:09:29 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-06 01:09:02 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-06 01:08:35 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | -0.059 |  |
| 2026-12-06 01:07:23 | Panadugama (Nilwala Ganga) | 5.04 | 🟡 Alert | -0.037 |  |
| 2026-12-06 01:06:56 | Ellagawa (Kalu Ganga) | 5.09 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-06 01:06:43 | Baddegama (Gin Ganga) | 2.44 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-06 01:06:29 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 01:06:12 | Magura (Kalu Ganga) | 2.26 | 🟢 Normal | -0.044 |  |
| 2026-12-06 01:06:03 | Manampitiya (Mahaweli Ganga) | 3.42 | 🟡 Alert | 0.067 | 🔺 Rising |
| 2026-12-06 01:05:18 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | -0.050 |  |
| 2026-12-06 01:04:14 | Dunamale (Aththanagalu Oya) | 2.01 | 🟢 Normal | 0.000 |  |
| 2026-12-06 01:04:01 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.64 | 🟢 Normal | -0.060 |  |
| 2026-12-06 01:03:42 | Glencourse (Kelani Ganga) | 9.99 | 🟢 Normal | -0.029 |  |
| 2026-12-06 01:03:37 | Thaldena (Mahaweli Ganga) | 1.18 | 🟢 Normal | -0.100 |  |
| 2026-12-06 01:03:24 | Thawalama (Gin Ganga) | 2.31 | 🟢 Normal | -0.054 |  |
| 2026-12-06 01:03:18 | Badalgama (Maha Oya) | 2.98 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-06 01:02:45 | Moragaswewa (Deduru Oya) | 3.84 | 🟢 Normal | 0.201 | 🔺 Rising |
| 2026-12-06 01:02:39 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 01:02:06 | Nakkala (Kumbukkan Oya) | 1.87 | 🟢 Normal | -0.059 |  |
| 2026-12-06 01:01:46 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-06 01:01:43 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-06 01:01:37 | Peradeniya (Mahaweli Ganga) | 3.02 | 🟢 Normal | -0.095 |  |
| 2026-12-06 01:01:21 | Padiyathalawa (Maduru Oya) | 3.40 | 🟢 Normal | -0.222 |  |
| 2026-12-06 01:00:59 | Giriulla (Maha Oya) | 1.83 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 01:06:03 | Manampitiya (Mahaweli Ganga) | 3.42 | 🟡 Alert | 0.067 | 🔺 Rising |
| 2026-12-06 01:19:45 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | 0.000 |  |
| 2026-12-06 01:07:23 | Panadugama (Nilwala Ganga) | 5.04 | 🟡 Alert | -0.037 |  |
| 2026-12-05 18:04:04 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 1.410 | 🔺 Rising |
| 2026-12-06 01:02:45 | Moragaswewa (Deduru Oya) | 3.84 | 🟢 Normal | 0.201 | 🔺 Rising |
| 2026-12-06 01:18:50 | Baddegama (Gin Ganga) | 2.46 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-05 23:09:32 | Horowpothana (Yan Oya) | 3.97 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-06 01:09:02 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-06 01:16:09 | Rathnapura (Kalu Ganga) | 1.56 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-06 01:01:43 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-06 01:03:18 | Badalgama (Maha Oya) | 2.98 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-06 01:06:56 | Ellagawa (Kalu Ganga) | 5.09 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-06 00:09:33 | Hanwella (Kelani Ganga) | 1.72 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-06 00:01:38 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 01:00:59 | Giriulla (Maha Oya) | 1.83 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:09:42 | Galgamuwa (Mee Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:03:40 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-12-06 01:02:39 | Moraketiya (Walawe Ganga) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:01:48 | Siyambalanduwa (Heda Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-06 01:04:14 | Dunamale (Aththanagalu Oya) | 2.01 | 🟢 Normal | 0.000 |  |
| 2026-12-06 01:06:29 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 01:09:29 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:05:19 | Thanthirimale (Malwathu Oya) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 01:01:46 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-06 00:03:15 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 01:14:18 | Wellawaya (Kirindi Oya) | 1.12 | 🟢 Normal | -0.009 |  |
| 2026-12-06 01:13:29 | Putupaula (Kalu Ganga) | 1.22 | 🟢 Normal | -0.018 |  |
| 2026-12-05 23:04:18 | Pitabeddara (Nilwala Ganga) | 1.92 | 🟢 Normal | -0.029 |  |
| 2026-12-06 01:03:42 | Glencourse (Kelani Ganga) | 9.99 | 🟢 Normal | -0.029 |  |
| 2026-12-06 01:06:12 | Magura (Kalu Ganga) | 2.26 | 🟢 Normal | -0.044 |  |
| 2026-12-06 01:18:03 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.048 |  |
| 2026-12-06 01:05:18 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | -0.050 |  |
| 2026-12-06 01:03:24 | Thawalama (Gin Ganga) | 2.31 | 🟢 Normal | -0.054 |  |
| 2026-12-06 01:02:06 | Nakkala (Kumbukkan Oya) | 1.87 | 🟢 Normal | -0.059 |  |
| 2026-12-06 01:08:35 | Nagalagam Street (Kelani Ganga) | 0.70 | 🟢 Normal | -0.059 |  |
| 2026-12-06 01:04:01 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.64 | 🟢 Normal | -0.060 |  |
| 2026-12-06 01:01:37 | Peradeniya (Mahaweli Ganga) | 3.02 | 🟢 Normal | -0.095 |  |
| 2026-12-06 01:03:37 | Thaldena (Mahaweli Ganga) | 1.18 | 🟢 Normal | -0.100 |  |
| 2026-12-06 01:01:21 | Padiyathalawa (Maduru Oya) | 3.40 | 🟢 Normal | -0.222 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)