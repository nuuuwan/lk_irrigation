# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_04:17:40-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,796 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **30** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 04:17:40 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-06 04:12:09 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 04:11:45 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-06 04:11:21 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | -0.046 |  |
| 2026-12-06 04:10:38 | Thawalama (Gin Ganga) | 2.12 | 🟢 Normal | -0.096 |  |
| 2026-12-06 04:09:31 | Kithulgala (Kelani Ganga) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-06 04:08:57 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.058 |  |
| 2026-12-06 04:07:25 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | 0.000 |  |
| 2026-12-06 04:06:57 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 04:05:49 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-06 04:05:39 | Dunamale (Aththanagalu Oya) | 1.95 | 🟢 Normal | -0.042 |  |
| 2026-12-06 04:05:20 | Manampitiya (Mahaweli Ganga) | 3.70 | 🟡 Alert | 0.101 | 🔺 Rising |
| 2026-12-06 04:04:21 | Rathnapura (Kalu Ganga) | 1.60 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-06 04:04:05 | Ellagawa (Kalu Ganga) | 5.08 | 🟢 Normal | 0.000 |  |
| 2026-12-06 04:04:04 | Hanwella (Kelani Ganga) | 1.77 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 04:03:48 | Panadugama (Nilwala Ganga) | 4.97 | 🟢 Normal | -0.027 |  |
| 2026-12-06 04:03:28 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 04:03:13 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-12-06 04:03:12 | Badalgama (Maha Oya) | 3.00 | 🟢 Normal | 0.000 |  |
| 2026-12-06 04:03:06 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 04:03:01 | Nakkala (Kumbukkan Oya) | 1.71 | 🟢 Normal | -0.029 |  |
| 2026-12-06 04:02:58 | Siyambalanduwa (Heda Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-06 04:02:40 | Moragaswewa (Deduru Oya) | 4.16 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-06 04:02:29 | Glencourse (Kelani Ganga) | 9.96 | 🟢 Normal | -0.010 |  |
| 2026-12-06 04:01:39 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 04:01:35 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-06 04:01:31 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-06 04:01:25 | Thaldena (Mahaweli Ganga) | 0.90 | 🟢 Normal | -0.128 |  |
| 2026-12-06 04:01:12 | Padiyathalawa (Maduru Oya) | 2.80 | 🟢 Normal | -0.104 |  |
| 2026-12-06 04:00:41 | Pitabeddara (Nilwala Ganga) | 1.82 | 🟢 Normal | -0.021 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 04:05:20 | Manampitiya (Mahaweli Ganga) | 3.70 | 🟡 Alert | 0.101 | 🔺 Rising |
| 2026-12-06 04:07:25 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | 0.000 |  |
| 2026-12-05 18:04:04 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 1.410 | 🔺 Rising |
| 2026-12-06 03:01:16 | Horowpothana (Yan Oya) | 4.12 | 🟢 Normal | 0.073 | 🔺 Rising |
| 2026-12-06 04:17:40 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-06 04:02:40 | Moragaswewa (Deduru Oya) | 4.16 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-06 04:03:06 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 04:04:21 | Rathnapura (Kalu Ganga) | 1.60 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-06 04:04:04 | Hanwella (Kelani Ganga) | 1.77 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 04:09:31 | Kithulgala (Kelani Ganga) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-06 04:01:31 | Nawalapitiya (Mahaweli Ganga) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-06 04:01:39 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:09:42 | Galgamuwa (Mee Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-06 04:05:49 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-06 04:04:05 | Ellagawa (Kalu Ganga) | 5.08 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:10:29 | Baddegama (Gin Ganga) | 2.47 | 🟢 Normal | 0.000 |  |
| 2026-12-06 04:02:58 | Siyambalanduwa (Heda Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-06 04:03:28 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-06 04:03:12 | Badalgama (Maha Oya) | 3.00 | 🟢 Normal | 0.000 |  |
| 2026-12-06 04:11:45 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:05:19 | Thanthirimale (Malwathu Oya) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 04:12:09 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-06 03:04:52 | Giriulla (Maha Oya) | 1.81 | 🟢 Normal | -0.010 |  |
| 2026-12-06 04:01:35 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-06 04:03:13 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-12-06 04:02:29 | Glencourse (Kelani Ganga) | 9.96 | 🟢 Normal | -0.010 |  |
| 2026-12-06 01:13:29 | Putupaula (Kalu Ganga) | 1.22 | 🟢 Normal | -0.018 |  |
| 2026-12-06 04:00:41 | Pitabeddara (Nilwala Ganga) | 1.82 | 🟢 Normal | -0.021 |  |
| 2026-12-06 04:03:48 | Panadugama (Nilwala Ganga) | 4.97 | 🟢 Normal | -0.027 |  |
| 2026-12-06 04:03:01 | Nakkala (Kumbukkan Oya) | 1.71 | 🟢 Normal | -0.029 |  |
| 2026-12-06 04:05:39 | Dunamale (Aththanagalu Oya) | 1.95 | 🟢 Normal | -0.042 |  |
| 2026-12-06 01:06:12 | Magura (Kalu Ganga) | 2.26 | 🟢 Normal | -0.044 |  |
| 2026-12-06 04:11:21 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | -0.046 |  |
| 2026-12-06 04:08:57 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | -0.058 |  |
| 2026-12-06 03:03:44 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.54 | 🟢 Normal | -0.060 |  |
| 2026-12-06 04:10:38 | Thawalama (Gin Ganga) | 2.12 | 🟢 Normal | -0.096 |  |
| 2026-12-06 04:01:12 | Padiyathalawa (Maduru Oya) | 2.80 | 🟢 Normal | -0.104 |  |
| 2026-12-06 03:06:55 | Peradeniya (Mahaweli Ganga) | 2.87 | 🟢 Normal | -0.104 |  |
| 2026-12-06 04:01:25 | Thaldena (Mahaweli Ganga) | 0.90 | 🟢 Normal | -0.128 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)