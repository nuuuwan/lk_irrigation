# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_20:21:33-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,930 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 20:21:33 | Dunamale (Aththanagalu Oya) | 1.15 | 🟢 Normal | -0.023 |  |
| 2026-12-30 20:12:43 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | -0.060 |  |
| 2026-12-30 20:10:30 | Rathnapura (Kalu Ganga) | 2.75 | 🟢 Normal | 0.161 | 🔺 Rising |
| 2026-12-30 20:09:29 | Katharagama (Menik Ganga) | 0.86 | 🟢 Normal | -0.019 |  |
| 2026-12-30 20:08:03 | Thawalama (Gin Ganga) | 2.33 | 🟢 Normal | 0.120 | 🔺 Rising |
| 2026-12-30 20:06:55 | Thalgahagoda (Nilwala Ganga) | 0.48 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-30 20:06:31 | Manampitiya (Mahaweli Ganga) | 3.61 | 🟡 Alert | 1.940 | 🔺 Rising |
| 2026-12-30 20:06:26 | Norwood (Kelani Ganga) | 1.10 | 🟢 Normal | -0.049 |  |
| 2026-12-30 20:06:20 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-30 20:04:53 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 20:04:52 | Baddegama (Gin Ganga) | 1.38 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-30 20:04:39 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.061 |  |
| 2026-12-30 20:04:37 | Pitabeddara (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-30 20:03:51 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-30 20:03:45 | Badalgama (Maha Oya) | 2.67 | 🟢 Normal | -0.051 |  |
| 2026-12-30 20:03:35 | Thaldena (Mahaweli Ganga) | 1.26 | 🟢 Normal | -0.090 |  |
| 2026-12-30 20:03:27 | Moraketiya (Walawe Ganga) | 3.75 | 🟡 Alert | 0.000 |  |
| 2026-12-30 20:03:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-30 20:03:18 | Glencourse (Kelani Ganga) | 9.31 | 🟢 Normal | -0.108 |  |
| 2026-12-30 20:03:09 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.021 |  |
| 2026-12-30 20:02:51 | Horowpothana (Yan Oya) | 3.14 | 🟢 Normal | 0.000 |  |
| 2026-12-30 20:02:51 | Nakkala (Kumbukkan Oya) | 1.85 | 🟢 Normal | -0.030 |  |
| 2026-12-30 20:02:37 | Siyambalanduwa (Heda Oya) | 1.83 | 🟢 Normal | -0.010 |  |
| 2026-12-30 20:02:35 | Hanwella (Kelani Ganga) | 1.34 | 🟢 Normal | -0.051 |  |
| 2026-12-30 20:02:27 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | -0.247 |  |
| 2026-12-30 20:02:18 | Panadugama (Nilwala Ganga) | 3.15 | 🟢 Normal | -0.023 |  |
| 2026-12-30 20:02:09 | Deraniyagala (Kelani Ganga) | 0.46 | 🟢 Normal | -0.031 |  |
| 2026-12-30 20:01:57 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-30 20:01:39 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 20:01:29 | Ellagawa (Kalu Ganga) | 5.46 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 20:01:26 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-30 20:01:23 | Peradeniya (Mahaweli Ganga) | 2.06 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-30 20:01:16 | Thanamalwila (Kirindi Oya) | 1.85 | 🟢 Normal | -0.050 |  |
| 2026-12-30 20:01:12 | Kuda Oya (Kirindi Oya) | 1.73 | 🟢 Normal | -0.030 |  |
| 2026-12-30 20:00:54 | Magura (Kalu Ganga) | 2.18 | 🟢 Normal | 0.187 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 20:06:31 | Manampitiya (Mahaweli Ganga) | 3.61 | 🟡 Alert | 1.940 | 🔺 Rising |
| 2026-12-30 20:03:27 | Moraketiya (Walawe Ganga) | 3.75 | 🟡 Alert | 0.000 |  |
| 2026-12-30 20:00:54 | Magura (Kalu Ganga) | 2.18 | 🟢 Normal | 0.187 | 🔺 Rising |
| 2026-12-30 20:10:30 | Rathnapura (Kalu Ganga) | 2.75 | 🟢 Normal | 0.161 | 🔺 Rising |
| 2026-12-30 20:08:03 | Thawalama (Gin Ganga) | 2.33 | 🟢 Normal | 0.120 | 🔺 Rising |
| 2026-12-30 18:04:20 | Weraganthota (Mahaweli Ganga) | 0.59 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-30 20:01:23 | Peradeniya (Mahaweli Ganga) | 2.06 | 🟢 Normal | 0.085 | 🔺 Rising |
| 2026-12-30 20:04:52 | Baddegama (Gin Ganga) | 1.38 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-30 20:06:55 | Thalgahagoda (Nilwala Ganga) | 0.48 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-30 20:01:29 | Ellagawa (Kalu Ganga) | 5.46 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-30 19:03:13 | Wellawaya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-30 20:01:39 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 20:02:51 | Horowpothana (Yan Oya) | 3.14 | 🟢 Normal | 0.000 |  |
| 2026-12-30 20:04:37 | Pitabeddara (Nilwala Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-30 20:01:57 | Padiyathalawa (Maduru Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-30 20:03:51 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-30 20:04:53 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 20:03:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-30 20:02:37 | Siyambalanduwa (Heda Oya) | 1.83 | 🟢 Normal | -0.010 |  |
| 2026-12-30 20:01:26 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-30 20:06:20 | Moragaswewa (Deduru Oya) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-30 20:09:29 | Katharagama (Menik Ganga) | 0.86 | 🟢 Normal | -0.019 |  |
| 2026-12-30 20:03:09 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.021 |  |
| 2026-12-30 18:01:10 | Thanthirimale (Malwathu Oya) | 1.47 | 🟢 Normal | -0.021 |  |
| 2026-12-30 20:02:18 | Panadugama (Nilwala Ganga) | 3.15 | 🟢 Normal | -0.023 |  |
| 2026-12-30 20:21:33 | Dunamale (Aththanagalu Oya) | 1.15 | 🟢 Normal | -0.023 |  |
| 2026-12-30 20:01:12 | Kuda Oya (Kirindi Oya) | 1.73 | 🟢 Normal | -0.030 |  |
| 2026-12-30 20:02:51 | Nakkala (Kumbukkan Oya) | 1.85 | 🟢 Normal | -0.030 |  |
| 2026-12-30 20:02:09 | Deraniyagala (Kelani Ganga) | 0.46 | 🟢 Normal | -0.031 |  |
| 2026-12-30 20:06:26 | Norwood (Kelani Ganga) | 1.10 | 🟢 Normal | -0.049 |  |
| 2026-12-30 20:01:16 | Thanamalwila (Kirindi Oya) | 1.85 | 🟢 Normal | -0.050 |  |
| 2026-12-30 20:03:45 | Badalgama (Maha Oya) | 2.67 | 🟢 Normal | -0.051 |  |
| 2026-12-30 20:02:35 | Hanwella (Kelani Ganga) | 1.34 | 🟢 Normal | -0.051 |  |
| 2026-12-30 20:12:43 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | -0.060 |  |
| 2026-12-30 17:05:29 | Galgamuwa (Mee Oya) | 0.56 | 🟢 Normal | -0.060 |  |
| 2026-12-30 20:04:39 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.061 |  |
| 2026-12-30 20:03:35 | Thaldena (Mahaweli Ganga) | 1.26 | 🟢 Normal | -0.090 |  |
| 2026-12-30 20:03:18 | Glencourse (Kelani Ganga) | 9.31 | 🟢 Normal | -0.108 |  |
| 2026-12-30 20:02:27 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | -0.247 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)