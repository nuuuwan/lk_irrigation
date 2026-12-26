# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--27_00:12:18-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **353,493 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 00:12:18 | Glencourse (Kelani Ganga) | 8.94 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-27 00:08:55 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:08:35 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-27 00:08:34 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:07:41 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:07:41 | Baddegama (Gin Ganga) | 1.63 | 🟢 Normal | -0.030 |  |
| 2026-12-27 00:06:49 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | -0.010 |  |
| 2026-12-27 00:06:04 | Hanwella (Kelani Ganga) | 0.67 | 🟢 Normal | -0.019 |  |
| 2026-12-27 00:05:01 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:04:49 | Panadugama (Nilwala Ganga) | 4.03 | 🟢 Normal | -180.000 |  |
| 2026-12-27 00:04:48 | Panadugama (Nilwala Ganga) | 4.08 | 🟢 Normal | -180.000 |  |
| 2026-12-27 00:04:19 | Siyambalanduwa (Heda Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:04:11 | Magura (Kalu Ganga) | 1.98 | 🟢 Normal | -0.020 |  |
| 2026-12-27 00:03:50 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-27 00:03:38 | Giriulla (Maha Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:03:14 | Holombuwa (Kelani Ganga) | 0.52 | 🟢 Normal | -0.010 |  |
| 2026-12-27 00:03:08 | Ellagawa (Kalu Ganga) | 4.96 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:02:55 | Horowpothana (Yan Oya) | 2.18 | 🟢 Normal | -0.005 |  |
| 2026-12-27 00:02:55 | Thaldena (Mahaweli Ganga) | 0.91 | 🟢 Normal | -0.025 |  |
| 2026-12-27 00:02:54 | Dunamale (Aththanagalu Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:02:40 | Rathnapura (Kalu Ganga) | 2.12 | 🟢 Normal | -0.040 |  |
| 2026-12-27 00:02:31 | Thawalama (Gin Ganga) | 2.26 | 🟢 Normal | -0.090 |  |
| 2026-12-27 00:02:30 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:02:25 | Kithulgala (Kelani Ganga) | 1.59 | 🟢 Normal | -0.041 |  |
| 2026-12-27 00:02:24 | Manampitiya (Mahaweli Ganga) | 3.23 | 🟡 Alert | -0.039 |  |
| 2026-12-27 00:02:20 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:01:54 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:01:53 | Nakkala (Kumbukkan Oya) | 1.59 | 🟢 Normal | -0.031 |  |
| 2026-12-27 00:01:41 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:01:39 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:01:36 | Moragaswewa (Deduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:01:20 | Thanamalwila (Kirindi Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:01:06 | Peradeniya (Mahaweli Ganga) | 2.12 | 🟢 Normal | -0.020 |  |
| 2026-12-27 00:00:59 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.76 | 🟢 Normal | 0.125 | 🔺 Rising |
| 2026-12-27 00:00:28 | Thalgahagoda (Nilwala Ganga) | 0.81 | 🟢 Normal | -0.021 |  |
| 2026-12-27 00:00:13 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 00:02:24 | Manampitiya (Mahaweli Ganga) | 3.23 | 🟡 Alert | -0.039 |  |
| 2026-12-26 18:00:11 | Weraganthota (Mahaweli Ganga) | -0.65 | 🟢 Normal | 0.193 | 🔺 Rising |
| 2026-12-27 00:00:59 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.76 | 🟢 Normal | 0.125 | 🔺 Rising |
| 2026-12-27 00:08:35 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-27 00:12:18 | Glencourse (Kelani Ganga) | 8.94 | 🟢 Normal | 0.036 | 🔺 Rising |
| 2026-12-27 00:03:50 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-26 17:11:31 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 00:01:41 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:01:36 | Moragaswewa (Deduru Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:08:34 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:01:54 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:03:38 | Giriulla (Maha Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-26 23:02:16 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:02:20 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:03:08 | Ellagawa (Kalu Ganga) | 4.96 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:02:30 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:00:13 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:04:19 | Siyambalanduwa (Heda Oya) | 1.47 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:02:54 | Dunamale (Aththanagalu Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:05:01 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:02:14 | Thanthirimale (Malwathu Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:08:55 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:07:41 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:01:20 | Thanamalwila (Kirindi Oya) | 1.36 | 🟢 Normal | 0.000 |  |
| 2026-12-27 00:02:55 | Horowpothana (Yan Oya) | 2.18 | 🟢 Normal | -0.005 |  |
| 2026-12-27 00:06:49 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | -0.010 |  |
| 2026-12-27 00:03:14 | Holombuwa (Kelani Ganga) | 0.52 | 🟢 Normal | -0.010 |  |
| 2026-12-27 00:06:04 | Hanwella (Kelani Ganga) | 0.67 | 🟢 Normal | -0.019 |  |
| 2026-12-27 00:04:11 | Magura (Kalu Ganga) | 1.98 | 🟢 Normal | -0.020 |  |
| 2026-12-27 00:01:06 | Peradeniya (Mahaweli Ganga) | 2.12 | 🟢 Normal | -0.020 |  |
| 2026-12-27 00:00:28 | Thalgahagoda (Nilwala Ganga) | 0.81 | 🟢 Normal | -0.021 |  |
| 2026-12-27 00:02:55 | Thaldena (Mahaweli Ganga) | 0.91 | 🟢 Normal | -0.025 |  |
| 2026-12-27 00:07:41 | Baddegama (Gin Ganga) | 1.63 | 🟢 Normal | -0.030 |  |
| 2026-12-27 00:01:53 | Nakkala (Kumbukkan Oya) | 1.59 | 🟢 Normal | -0.031 |  |
| 2026-12-27 00:02:40 | Rathnapura (Kalu Ganga) | 2.12 | 🟢 Normal | -0.040 |  |
| 2026-12-27 00:02:25 | Kithulgala (Kelani Ganga) | 1.59 | 🟢 Normal | -0.041 |  |
| 2026-12-26 22:08:42 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.089 |  |
| 2026-12-27 00:02:31 | Thawalama (Gin Ganga) | 2.26 | 🟢 Normal | -0.090 |  |
| 2026-12-27 00:04:49 | Panadugama (Nilwala Ganga) | 4.03 | 🟢 Normal | -180.000 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)