# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--01_14:19:14-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **330,716 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 14:19:14 | Baddegama (Gin Ganga) | 1.70 | 🟢 Normal | -0.163 |  |
| 2026-12-01 14:17:41 | Thalgahagoda (Nilwala Ganga) | 1.28 | 🟢 Normal | -0.019 |  |
| 2026-12-01 14:17:03 | Urawa (Nilwala Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:11:57 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:09:51 | Magura (Kalu Ganga) | 2.02 | 🟢 Normal | -0.078 |  |
| 2026-12-01 14:09:04 | Holombuwa (Kelani Ganga) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-12-01 14:08:06 | Badalgama (Maha Oya) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:08:01 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.191 | 🔺 Rising |
| 2026-12-01 14:07:17 | Moraketiya (Walawe Ganga) | 1.15 | 🟢 Normal | -0.039 |  |
| 2026-12-01 14:06:36 | Thanthirimale (Malwathu Oya) | 1.08 | 🟢 Normal | -0.016 |  |
| 2026-12-01 14:06:34 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | -1.565 |  |
| 2026-12-01 14:06:11 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | -1.565 |  |
| 2026-12-01 14:06:03 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:05:42 | Ellagawa (Kalu Ganga) | 5.24 | 🟢 Normal | -0.039 |  |
| 2026-12-01 14:05:38 | Panadugama (Nilwala Ganga) | 4.57 | 🟢 Normal | -0.029 |  |
| 2026-12-01 14:05:38 | Thawalama (Gin Ganga) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:05:25 | Galgamuwa (Mee Oya) | 0.15 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:05:24 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | -0.022 |  |
| 2026-12-01 14:04:56 | Glencourse (Kelani Ganga) | 9.90 | 🟢 Normal | -0.010 |  |
| 2026-12-01 14:04:19 | Hanwella (Kelani Ganga) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-01 14:04:17 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:04:06 | Putupaula (Kalu Ganga) | 0.74 | 🟢 Normal | -0.022 |  |
| 2026-12-01 14:03:52 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:03:52 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | -0.020 |  |
| 2026-12-01 14:03:11 | Rathnapura (Kalu Ganga) | 1.60 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 14:02:47 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:02:44 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-01 14:02:42 | Thaldena (Mahaweli Ganga) | 0.42 | 🟢 Normal | -0.011 |  |
| 2026-12-01 14:02:39 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.48 | 🟢 Normal | -0.042 |  |
| 2026-12-01 14:02:37 | Moragaswewa (Deduru Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:02:26 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:02:16 | Pitabeddara (Nilwala Ganga) | 1.35 | 🟢 Normal | -0.021 |  |
| 2026-12-01 14:01:50 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-01 14:01:45 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:01:37 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | -0.005 |  |
| 2026-12-01 14:01:19 | Manampitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-01 14:00:51 | Horowpothana (Yan Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:00:13 | Nakkala (Kumbukkan Oya) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:00:06 | Siyambalanduwa (Heda Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:59:09 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 14:08:01 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.191 | 🔺 Rising |
| 2026-12-01 14:02:44 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-01 14:01:50 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-01 14:01:19 | Manampitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-01 14:03:11 | Rathnapura (Kalu Ganga) | 1.60 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 14:02:47 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:00:13 | Nakkala (Kumbukkan Oya) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:02:37 | Moragaswewa (Deduru Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:01:45 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:11:57 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:04:17 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:00:51 | Horowpothana (Yan Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:05:25 | Galgamuwa (Mee Oya) | 0.15 | 🟢 Normal | 0.000 |  |
| 2026-12-01 13:59:09 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:00:06 | Siyambalanduwa (Heda Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:06:03 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:08:06 | Badalgama (Maha Oya) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:05:38 | Thawalama (Gin Ganga) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:03:52 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:17:03 | Urawa (Nilwala Ganga) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:02:26 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-01 14:01:37 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | -0.005 |  |
| 2026-12-01 14:04:19 | Hanwella (Kelani Ganga) | 1.66 | 🟢 Normal | -0.010 |  |
| 2026-12-01 14:09:04 | Holombuwa (Kelani Ganga) | 0.71 | 🟢 Normal | -0.010 |  |
| 2026-12-01 14:04:56 | Glencourse (Kelani Ganga) | 9.90 | 🟢 Normal | -0.010 |  |
| 2026-12-01 14:02:42 | Thaldena (Mahaweli Ganga) | 0.42 | 🟢 Normal | -0.011 |  |
| 2026-12-01 14:06:36 | Thanthirimale (Malwathu Oya) | 1.08 | 🟢 Normal | -0.016 |  |
| 2026-12-01 14:17:41 | Thalgahagoda (Nilwala Ganga) | 1.28 | 🟢 Normal | -0.019 |  |
| 2026-12-01 14:03:52 | Wellawaya (Kirindi Oya) | 1.21 | 🟢 Normal | -0.020 |  |
| 2026-12-01 14:02:16 | Pitabeddara (Nilwala Ganga) | 1.35 | 🟢 Normal | -0.021 |  |
| 2026-12-01 14:05:24 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | -0.022 |  |
| 2026-12-01 14:04:06 | Putupaula (Kalu Ganga) | 0.74 | 🟢 Normal | -0.022 |  |
| 2026-12-01 14:05:38 | Panadugama (Nilwala Ganga) | 4.57 | 🟢 Normal | -0.029 |  |
| 2026-12-01 14:07:17 | Moraketiya (Walawe Ganga) | 1.15 | 🟢 Normal | -0.039 |  |
| 2026-12-01 14:05:42 | Ellagawa (Kalu Ganga) | 5.24 | 🟢 Normal | -0.039 |  |
| 2026-12-01 14:02:39 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.48 | 🟢 Normal | -0.042 |  |
| 2026-12-01 14:09:51 | Magura (Kalu Ganga) | 2.02 | 🟢 Normal | -0.078 |  |
| 2026-12-01 14:19:14 | Baddegama (Gin Ganga) | 1.70 | 🟢 Normal | -0.163 |  |
| 2026-12-01 14:06:34 | Kuda Oya (Kirindi Oya) | 1.58 | 🟢 Normal | -1.565 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)