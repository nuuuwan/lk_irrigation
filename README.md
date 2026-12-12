# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_04:20:21-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,068 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 04:20:21 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 04:16:55 | Glencourse (Kelani Ganga) | 10.75 | 🟢 Normal | -0.140 |  |
| 2026-12-13 04:15:21 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 04:14:53 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 04:13:15 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | -0.008 |  |
| 2026-12-13 04:12:27 | Baddegama (Gin Ganga) | 1.38 | 🟢 Normal | 4.000 | 🔺 Rising |
| 2026-12-13 04:12:09 | Baddegama (Gin Ganga) | 1.36 | 🟢 Normal | 4.000 | 🔺 Rising |
| 2026-12-13 04:11:50 | Nagalagam Street (Kelani Ganga) | 0.79 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-13 04:09:57 | Katharagama (Menik Ganga) | 0.15 | 🟢 Normal | -0.102 |  |
| 2026-12-13 04:09:45 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 04:09:35 | Rathnapura (Kalu Ganga) | 2.23 | 🟢 Normal | -0.111 |  |
| 2026-12-13 04:07:33 | Badalgama (Maha Oya) | 2.90 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 04:05:21 | Siyambalanduwa (Heda Oya) | 1.69 | 🟢 Normal | -0.030 |  |
| 2026-12-13 04:05:16 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-13 04:05:04 | Manampitiya (Mahaweli Ganga) | 4.00 | 🟡 Alert | 0.195 | 🔺 Rising |
| 2026-12-13 04:04:39 | Hanwella (Kelani Ganga) | 2.72 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-13 04:04:09 | Deraniyagala (Kelani Ganga) | 0.72 | 🟢 Normal | -0.051 |  |
| 2026-12-13 04:03:40 | Nawalapitiya (Mahaweli Ganga) | 1.36 | 🟢 Normal | -0.053 |  |
| 2026-12-13 04:03:32 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 04:03:32 | Norwood (Kelani Ganga) | 1.02 | 🟢 Normal | -0.032 |  |
| 2026-12-13 04:03:23 | Giriulla (Maha Oya) | 1.76 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 04:03:21 | Ellagawa (Kalu Ganga) | 5.98 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-13 04:03:00 | Nakkala (Kumbukkan Oya) | 1.92 | 🟢 Normal | -0.059 |  |
| 2026-12-13 04:02:29 | Moragaswewa (Deduru Oya) | 1.68 | 🟢 Normal | 0.177 | 🔺 Rising |
| 2026-12-13 04:02:17 | Peradeniya (Mahaweli Ganga) | 3.68 | 🟢 Normal | 0.000 |  |
| 2026-12-13 04:02:16 | Peradeniya (Mahaweli Ganga) | 3.68 | 🟢 Normal | 0.000 |  |
| 2026-12-13 04:02:14 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-13 04:02:10 | Horowpothana (Yan Oya) | 2.33 | 🟢 Normal | -0.020 |  |
| 2026-12-13 04:02:08 | Pitabeddara (Nilwala Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-13 04:02:08 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.179 |  |
| 2026-12-13 04:01:56 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | -0.059 |  |
| 2026-12-13 04:01:35 | Thaldena (Mahaweli Ganga) | 1.20 | 🟢 Normal | -0.080 |  |
| 2026-12-13 04:01:12 | Padiyathalawa (Maduru Oya) | 1.65 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 04:05:04 | Manampitiya (Mahaweli Ganga) | 4.00 | 🟡 Alert | 0.195 | 🔺 Rising |
| 2026-12-12 18:00:44 | Thanthirimale (Malwathu Oya) | 6.00 | 🟡 Alert | -0.071 |  |
| 2026-12-13 03:02:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.46 | 🟢 Normal | 8.471 | 🔺 Rising |
| 2026-12-13 04:12:27 | Baddegama (Gin Ganga) | 1.38 | 🟢 Normal | 4.000 | 🔺 Rising |
| 2026-12-13 04:02:29 | Moragaswewa (Deduru Oya) | 1.68 | 🟢 Normal | 0.177 | 🔺 Rising |
| 2026-12-13 04:04:39 | Hanwella (Kelani Ganga) | 2.72 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-13 04:03:21 | Ellagawa (Kalu Ganga) | 5.98 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-13 04:11:50 | Nagalagam Street (Kelani Ganga) | 0.79 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-13 01:14:50 | Putupaula (Kalu Ganga) | 0.51 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-13 04:03:23 | Giriulla (Maha Oya) | 1.76 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 03:02:16 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-13 03:21:57 | Thalgahagoda (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-13 04:07:33 | Badalgama (Maha Oya) | 2.90 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 04:09:45 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 18:06:44 | Weraganthota (Mahaweli Ganga) | -0.02 | 🟢 Normal | 0.000 |  |
| 2026-12-13 04:03:32 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:02:42 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-13 04:02:08 | Pitabeddara (Nilwala Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-13 03:27:05 | Panadugama (Nilwala Ganga) | 3.45 | 🟢 Normal | 0.000 |  |
| 2026-12-13 04:01:12 | Padiyathalawa (Maduru Oya) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-13 04:15:21 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 04:20:21 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 04:02:17 | Peradeniya (Mahaweli Ganga) | 3.68 | 🟢 Normal | 0.000 |  |
| 2026-12-13 04:05:16 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-13 04:13:15 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | -0.008 |  |
| 2026-12-13 04:02:14 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-13 04:02:10 | Horowpothana (Yan Oya) | 2.33 | 🟢 Normal | -0.020 |  |
| 2026-12-13 04:05:21 | Siyambalanduwa (Heda Oya) | 1.69 | 🟢 Normal | -0.030 |  |
| 2026-12-13 04:03:32 | Norwood (Kelani Ganga) | 1.02 | 🟢 Normal | -0.032 |  |
| 2026-12-13 04:04:09 | Deraniyagala (Kelani Ganga) | 0.72 | 🟢 Normal | -0.051 |  |
| 2026-12-13 04:03:40 | Nawalapitiya (Mahaweli Ganga) | 1.36 | 🟢 Normal | -0.053 |  |
| 2026-12-13 04:01:56 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | -0.059 |  |
| 2026-12-13 04:03:00 | Nakkala (Kumbukkan Oya) | 1.92 | 🟢 Normal | -0.059 |  |
| 2026-12-13 04:01:35 | Thaldena (Mahaweli Ganga) | 1.20 | 🟢 Normal | -0.080 |  |
| 2026-12-13 04:09:57 | Katharagama (Menik Ganga) | 0.15 | 🟢 Normal | -0.102 |  |
| 2026-12-13 04:09:35 | Rathnapura (Kalu Ganga) | 2.23 | 🟢 Normal | -0.111 |  |
| 2026-12-13 04:16:55 | Glencourse (Kelani Ganga) | 10.75 | 🟢 Normal | -0.140 |  |
| 2026-12-13 04:02:08 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | -0.179 |  |
| 2026-12-13 03:11:31 | Magura (Kalu Ganga) | 2.55 | 🟢 Normal | -684.000 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)