# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--14_09:25:44-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,167 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 09:25:44 | Panadugama (Nilwala Ganga) | 3.35 | 🟢 Normal | 0.000 |  |
| 2026-12-14 09:19:09 | Padiyathalawa (Maduru Oya) | 1.47 | 🟢 Normal | -0.017 |  |
| 2026-12-14 09:17:23 | Urawa (Nilwala Ganga) | 0.87 | 🟢 Normal | -0.011 |  |
| 2026-12-14 09:17:12 | Thalgahagoda (Nilwala Ganga) | 0.65 | 🟢 Normal | -0.018 |  |
| 2026-12-14 09:17:05 | Panadugama (Nilwala Ganga) | 3.35 | 🟢 Normal | 0.000 |  |
| 2026-12-14 09:10:58 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-14 09:09:45 | Magura (Kalu Ganga) | 2.17 | 🟢 Normal | -0.119 |  |
| 2026-12-14 09:09:34 | Thawalama (Gin Ganga) | 1.62 | 🟢 Normal | -0.028 |  |
| 2026-12-14 09:06:36 | Baddegama (Gin Ganga) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-14 09:06:32 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | -0.011 |  |
| 2026-12-14 09:06:16 | Moragaswewa (Deduru Oya) | 4.14 | 🟢 Normal | 0.000 |  |
| 2026-12-14 09:05:41 | Glencourse (Kelani Ganga) | 10.04 | 🟢 Normal | -0.085 |  |
| 2026-12-14 09:05:15 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-14 09:04:42 | Holombuwa (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-14 09:04:18 | Katharagama (Menik Ganga) | -0.03 | 🟢 Normal | -0.010 |  |
| 2026-12-14 09:04:12 | Rathnapura (Kalu Ganga) | 1.90 | 🟢 Normal | -0.058 |  |
| 2026-12-14 09:04:02 | Ellagawa (Kalu Ganga) | 5.59 | 🟢 Normal | -0.030 |  |
| 2026-12-14 09:03:20 | Hanwella (Kelani Ganga) | 2.21 | 🟢 Normal | -0.060 |  |
| 2026-12-14 09:03:14 | Wellawaya (Kirindi Oya) | 0.92 | 🟢 Normal | -0.010 |  |
| 2026-12-14 09:03:12 | Galgamuwa (Mee Oya) | 1.11 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 09:03:03 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-14 09:03:02 | Giriulla (Maha Oya) | 2.31 | 🟢 Normal | -0.021 |  |
| 2026-12-14 09:02:49 | Badalgama (Maha Oya) | 3.30 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-14 09:02:48 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-14 09:02:46 | Thanthirimale (Malwathu Oya) | 2.57 | 🟢 Normal | -0.010 |  |
| 2026-12-14 09:02:42 | Nakkala (Kumbukkan Oya) | 1.51 | 🟢 Normal | -0.010 |  |
| 2026-12-14 09:02:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.47 | 🟢 Normal | -0.040 |  |
| 2026-12-14 09:02:31 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 09:02:18 | Weraganthota (Mahaweli Ganga) | 0.23 | 🟢 Normal | 0.254 | 🔺 Rising |
| 2026-12-14 09:02:16 | Thanamalwila (Kirindi Oya) | 1.05 | 🟢 Normal | -0.030 |  |
| 2026-12-14 09:01:46 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-14 09:01:46 | Manampitiya (Mahaweli Ganga) | 3.70 | 🟡 Alert | 0.070 | 🔺 Rising |
| 2026-12-14 09:01:31 | Siyambalanduwa (Heda Oya) | 1.19 | 🟢 Normal | -0.041 |  |
| 2026-12-14 09:01:26 | Horowpothana (Yan Oya) | 2.36 | 🟢 Normal | -0.010 |  |
| 2026-12-14 09:01:21 | Putupaula (Kalu Ganga) | 0.90 | 🟢 Normal | -0.085 |  |
| 2026-12-14 09:01:19 | Dunamale (Aththanagalu Oya) | 1.24 | 🟢 Normal | -0.011 |  |
| 2026-12-14 09:01:14 | Peradeniya (Mahaweli Ganga) | 3.45 | 🟢 Normal | -0.090 |  |
| 2026-12-14 09:00:26 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.124 |  |
| 2026-12-14 09:00:25 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-14 09:00:15 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 09:01:46 | Manampitiya (Mahaweli Ganga) | 3.70 | 🟡 Alert | 0.070 | 🔺 Rising |
| 2026-12-14 09:02:18 | Weraganthota (Mahaweli Ganga) | 0.23 | 🟢 Normal | 0.254 | 🔺 Rising |
| 2026-12-14 09:00:25 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-14 09:02:49 | Badalgama (Maha Oya) | 3.30 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-14 09:02:48 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-14 09:03:12 | Galgamuwa (Mee Oya) | 1.11 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-14 09:05:15 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-14 09:06:16 | Moragaswewa (Deduru Oya) | 4.14 | 🟢 Normal | 0.000 |  |
| 2026-12-14 09:01:46 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-14 09:02:31 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 09:10:58 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-14 09:25:44 | Panadugama (Nilwala Ganga) | 3.35 | 🟢 Normal | 0.000 |  |
| 2026-12-14 09:03:03 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-14 09:04:42 | Holombuwa (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-14 09:00:15 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-14 09:04:18 | Katharagama (Menik Ganga) | -0.03 | 🟢 Normal | -0.010 |  |
| 2026-12-14 09:02:42 | Nakkala (Kumbukkan Oya) | 1.51 | 🟢 Normal | -0.010 |  |
| 2026-12-14 09:01:26 | Horowpothana (Yan Oya) | 2.36 | 🟢 Normal | -0.010 |  |
| 2026-12-14 09:03:14 | Wellawaya (Kirindi Oya) | 0.92 | 🟢 Normal | -0.010 |  |
| 2026-12-14 09:06:36 | Baddegama (Gin Ganga) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-14 09:02:46 | Thanthirimale (Malwathu Oya) | 2.57 | 🟢 Normal | -0.010 |  |
| 2026-12-14 09:06:32 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | -0.011 |  |
| 2026-12-14 09:01:19 | Dunamale (Aththanagalu Oya) | 1.24 | 🟢 Normal | -0.011 |  |
| 2026-12-14 09:17:23 | Urawa (Nilwala Ganga) | 0.87 | 🟢 Normal | -0.011 |  |
| 2026-12-14 09:19:09 | Padiyathalawa (Maduru Oya) | 1.47 | 🟢 Normal | -0.017 |  |
| 2026-12-14 09:17:12 | Thalgahagoda (Nilwala Ganga) | 0.65 | 🟢 Normal | -0.018 |  |
| 2026-12-14 09:03:02 | Giriulla (Maha Oya) | 2.31 | 🟢 Normal | -0.021 |  |
| 2026-12-14 09:09:34 | Thawalama (Gin Ganga) | 1.62 | 🟢 Normal | -0.028 |  |
| 2026-12-14 09:04:02 | Ellagawa (Kalu Ganga) | 5.59 | 🟢 Normal | -0.030 |  |
| 2026-12-14 09:02:16 | Thanamalwila (Kirindi Oya) | 1.05 | 🟢 Normal | -0.030 |  |
| 2026-12-14 09:02:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.47 | 🟢 Normal | -0.040 |  |
| 2026-12-14 09:01:31 | Siyambalanduwa (Heda Oya) | 1.19 | 🟢 Normal | -0.041 |  |
| 2026-12-14 09:04:12 | Rathnapura (Kalu Ganga) | 1.90 | 🟢 Normal | -0.058 |  |
| 2026-12-14 09:03:20 | Hanwella (Kelani Ganga) | 2.21 | 🟢 Normal | -0.060 |  |
| 2026-12-14 09:05:41 | Glencourse (Kelani Ganga) | 10.04 | 🟢 Normal | -0.085 |  |
| 2026-12-14 09:01:21 | Putupaula (Kalu Ganga) | 0.90 | 🟢 Normal | -0.085 |  |
| 2026-12-14 09:01:14 | Peradeniya (Mahaweli Ganga) | 3.45 | 🟢 Normal | -0.090 |  |
| 2026-12-14 09:09:45 | Magura (Kalu Ganga) | 2.17 | 🟢 Normal | -0.119 |  |
| 2026-12-14 09:00:26 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.124 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)