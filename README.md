# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--01_00:12:48-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **330,194 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 00:12:48 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.066 |  |
| 2026-12-01 00:10:00 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:07:37 | Baddegama (Gin Ganga) | 1.84 | 🟢 Normal | -0.030 |  |
| 2026-12-01 00:07:32 | Padiyathalawa (Maduru Oya) | 0.42 | 🟢 Normal | -0.003 |  |
| 2026-12-01 00:06:51 | Thalgahagoda (Nilwala Ganga) | 1.46 | 🟡 Alert | 0.000 |  |
| 2026-12-01 00:06:13 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:06:12 | Moragaswewa (Deduru Oya) | 0.90 | 🟢 Normal | 6.344 | 🔺 Rising |
| 2026-12-01 00:06:08 | Putupaula (Kalu Ganga) | 1.02 | 🟢 Normal | -0.020 |  |
| 2026-12-01 00:05:48 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:05:22 | Peradeniya (Mahaweli Ganga) | 2.66 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-01 00:05:19 | Pitabeddara (Nilwala Ganga) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-01 00:05:00 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | -0.020 |  |
| 2026-12-01 00:04:44 | Magura (Kalu Ganga) | 2.91 | 🟢 Normal | 0.285 | 🔺 Rising |
| 2026-12-01 00:04:36 | Hanwella (Kelani Ganga) | 1.60 | 🟢 Normal | -0.011 |  |
| 2026-12-01 00:04:21 | Rathnapura (Kalu Ganga) | 1.90 | 🟢 Normal | -0.032 |  |
| 2026-12-01 00:04:09 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.44 | 🟢 Normal | -0.019 |  |
| 2026-12-01 00:03:37 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:03:21 | Thawalama (Gin Ganga) | 2.43 | 🟢 Normal | -0.021 |  |
| 2026-12-01 00:03:20 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:03:18 | Siyambalanduwa (Heda Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:03:16 | Giriulla (Maha Oya) | 1.46 | 🟢 Normal | -0.013 |  |
| 2026-12-01 00:03:15 | Kithulgala (Kelani Ganga) | 1.74 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-01 00:02:57 | Panadugama (Nilwala Ganga) | 5.06 | 🟡 Alert | -0.174 |  |
| 2026-12-01 00:02:45 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | -0.010 |  |
| 2026-12-01 00:02:30 | Ellagawa (Kalu Ganga) | 5.60 | 🟢 Normal | -0.029 |  |
| 2026-12-01 00:02:26 | Manampitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:02:25 | Moragaswewa (Deduru Oya) | 0.50 | 🟢 Normal | 6.344 | 🔺 Rising |
| 2026-12-01 00:02:24 | Dunamale (Aththanagalu Oya) | 2.16 | 🟢 Normal | -0.020 |  |
| 2026-12-01 00:02:11 | Badalgama (Maha Oya) | 2.75 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:02:09 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:01:34 | Glencourse (Kelani Ganga) | 9.92 | 🟢 Normal | -0.069 |  |
| 2026-12-01 00:01:28 | Nakkala (Kumbukkan Oya) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:01:21 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-01 00:01:16 | Horowpothana (Yan Oya) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:01:07 | Thaldena (Mahaweli Ganga) | 0.42 | 🟢 Normal | -0.011 |  |
| 2026-12-01 00:00:43 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 00:06:51 | Thalgahagoda (Nilwala Ganga) | 1.46 | 🟡 Alert | 0.000 |  |
| 2026-12-01 00:02:57 | Panadugama (Nilwala Ganga) | 5.06 | 🟡 Alert | -0.174 |  |
| 2026-12-01 00:06:12 | Moragaswewa (Deduru Oya) | 0.90 | 🟢 Normal | 6.344 | 🔺 Rising |
| 2026-12-01 00:04:44 | Magura (Kalu Ganga) | 2.91 | 🟢 Normal | 0.285 | 🔺 Rising |
| 2026-11-30 18:00:20 | Weraganthota (Mahaweli Ganga) | -2.35 | 🟢 Normal | 0.136 | 🔺 Rising |
| 2026-12-01 00:05:22 | Peradeniya (Mahaweli Ganga) | 2.66 | 🟢 Normal | 0.089 | 🔺 Rising |
| 2026-12-01 00:03:15 | Kithulgala (Kelani Ganga) | 1.74 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-01 00:01:21 | Wellawaya (Kirindi Oya) | 1.27 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-01 00:01:28 | Nakkala (Kumbukkan Oya) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:03:20 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:03:37 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:01:16 | Horowpothana (Yan Oya) | 1.95 | 🟢 Normal | 0.000 |  |
| 2026-11-30 18:06:15 | Galgamuwa (Mee Oya) | 0.17 | 🟢 Normal | 0.000 |  |
| 2026-11-30 23:05:32 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:02:09 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:03:18 | Siyambalanduwa (Heda Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:10:00 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:02:11 | Badalgama (Maha Oya) | 2.75 | 🟢 Normal | 0.000 |  |
| 2026-11-30 22:05:09 | Holombuwa (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:02:26 | Manampitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:06:13 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-01 00:07:32 | Padiyathalawa (Maduru Oya) | 0.42 | 🟢 Normal | -0.003 |  |
| 2026-12-01 00:05:19 | Pitabeddara (Nilwala Ganga) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-01 00:02:45 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | -0.010 |  |
| 2026-11-30 18:00:44 | Thanthirimale (Malwathu Oya) | 1.21 | 🟢 Normal | -0.010 |  |
| 2026-12-01 00:00:43 | Moraketiya (Walawe Ganga) | 1.71 | 🟢 Normal | -0.010 |  |
| 2026-12-01 00:01:07 | Thaldena (Mahaweli Ganga) | 0.42 | 🟢 Normal | -0.011 |  |
| 2026-12-01 00:04:36 | Hanwella (Kelani Ganga) | 1.60 | 🟢 Normal | -0.011 |  |
| 2026-12-01 00:03:16 | Giriulla (Maha Oya) | 1.46 | 🟢 Normal | -0.013 |  |
| 2026-12-01 00:04:09 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.44 | 🟢 Normal | -0.019 |  |
| 2026-12-01 00:06:08 | Putupaula (Kalu Ganga) | 1.02 | 🟢 Normal | -0.020 |  |
| 2026-12-01 00:02:24 | Dunamale (Aththanagalu Oya) | 2.16 | 🟢 Normal | -0.020 |  |
| 2026-12-01 00:05:00 | Thanamalwila (Kirindi Oya) | 1.30 | 🟢 Normal | -0.020 |  |
| 2026-12-01 00:03:21 | Thawalama (Gin Ganga) | 2.43 | 🟢 Normal | -0.021 |  |
| 2026-12-01 00:02:30 | Ellagawa (Kalu Ganga) | 5.60 | 🟢 Normal | -0.029 |  |
| 2026-12-01 00:07:37 | Baddegama (Gin Ganga) | 1.84 | 🟢 Normal | -0.030 |  |
| 2026-12-01 00:04:21 | Rathnapura (Kalu Ganga) | 1.90 | 🟢 Normal | -0.032 |  |
| 2026-12-01 00:12:48 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.066 |  |
| 2026-12-01 00:01:34 | Glencourse (Kelani Ganga) | 9.92 | 🟢 Normal | -0.069 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)