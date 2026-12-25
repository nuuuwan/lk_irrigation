# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--25_22:17:33-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,519 measurements** from **39** stations.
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
| 2026-12-25 22:17:33 | Ellagawa (Kalu Ganga) | 4.75 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-25 22:14:08 | Rathnapura (Kalu Ganga) | 2.09 | 🟢 Normal | 0.285 | 🔺 Rising |
| 2026-12-25 22:09:42 | Putupaula (Kalu Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:08:55 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:08:30 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.230 | 🔺 Rising |
| 2026-12-25 22:08:01 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:07:38 | Kithulgala (Kelani Ganga) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:07:20 | Thaldena (Mahaweli Ganga) | 1.69 | 🟢 Normal | 0.084 | 🔺 Rising |
| 2026-12-25 22:06:51 | Hanwella (Kelani Ganga) | 0.80 | 🟢 Normal | -0.019 |  |
| 2026-12-25 22:06:19 | Padiyathalawa (Maduru Oya) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:05:23 | Baddegama (Gin Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:05:06 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 22:05:00 | Thalgahagoda (Nilwala Ganga) | 0.93 | 🟢 Normal | -0.030 |  |
| 2026-12-25 22:04:47 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:04:32 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:03:47 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:03:47 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:03:33 | Thawalama (Gin Ganga) | 2.05 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-25 22:03:27 | Magura (Kalu Ganga) | 2.27 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-25 22:03:23 | Badalgama (Maha Oya) | 2.37 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:03:13 | Giriulla (Maha Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:02:53 | Panadugama (Nilwala Ganga) | 3.64 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-25 22:02:40 | Siyambalanduwa (Heda Oya) | 3.74 | 🟢 Normal | -0.161 |  |
| 2026-12-25 22:02:30 | Nakkala (Kumbukkan Oya) | 2.49 | 🟢 Normal | 0.140 | 🔺 Rising |
| 2026-12-25 22:02:13 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 22:01:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.54 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-25 22:01:52 | Dunamale (Aththanagalu Oya) | 0.90 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 22:01:44 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:01:44 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:01:37 | Manampitiya (Mahaweli Ganga) | 3.80 | 🟡 Alert | 0.030 | 🔺 Rising |
| 2026-12-25 22:01:36 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:01:35 | Moragaswewa (Deduru Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:01:24 | Glencourse (Kelani Ganga) | 9.02 | 🟢 Normal | -0.040 |  |
| 2026-12-25 22:01:09 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 22:00:57 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:00:16 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 22:01:37 | Manampitiya (Mahaweli Ganga) | 3.80 | 🟡 Alert | 0.030 | 🔺 Rising |
| 2026-12-25 22:14:08 | Rathnapura (Kalu Ganga) | 2.09 | 🟢 Normal | 0.285 | 🔺 Rising |
| 2026-12-25 22:08:30 | Urawa (Nilwala Ganga) | 1.10 | 🟢 Normal | 0.230 | 🔺 Rising |
| 2026-12-25 22:02:30 | Nakkala (Kumbukkan Oya) | 2.49 | 🟢 Normal | 0.140 | 🔺 Rising |
| 2026-12-25 22:07:20 | Thaldena (Mahaweli Ganga) | 1.69 | 🟢 Normal | 0.084 | 🔺 Rising |
| 2026-12-25 22:03:33 | Thawalama (Gin Ganga) | 2.05 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-25 18:05:02 | Weraganthota (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-25 22:03:27 | Magura (Kalu Ganga) | 2.27 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-25 22:17:33 | Ellagawa (Kalu Ganga) | 4.75 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-25 22:02:53 | Panadugama (Nilwala Ganga) | 3.64 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-25 22:01:54 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.54 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-25 22:02:13 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 22:01:52 | Dunamale (Aththanagalu Oya) | 0.90 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 22:01:09 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 22:05:06 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 22:07:38 | Kithulgala (Kelani Ganga) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:03:47 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:01:35 | Moragaswewa (Deduru Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:01:44 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:03:13 | Giriulla (Maha Oya) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:00:57 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:05:12 | Galgamuwa (Mee Oya) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:08:55 | Pitabeddara (Nilwala Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:03:47 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:04:32 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:05:23 | Baddegama (Gin Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:06:19 | Padiyathalawa (Maduru Oya) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:01:36 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:01:44 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:09:42 | Putupaula (Kalu Ganga) | 0.20 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:03:23 | Badalgama (Maha Oya) | 2.37 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:04:47 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:00:48 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:08:01 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-25 22:06:51 | Hanwella (Kelani Ganga) | 0.80 | 🟢 Normal | -0.019 |  |
| 2026-12-25 22:00:16 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | -0.020 |  |
| 2026-12-25 22:05:00 | Thalgahagoda (Nilwala Ganga) | 0.93 | 🟢 Normal | -0.030 |  |
| 2026-12-25 22:01:24 | Glencourse (Kelani Ganga) | 9.02 | 🟢 Normal | -0.040 |  |
| 2026-12-25 22:02:40 | Siyambalanduwa (Heda Oya) | 3.74 | 🟢 Normal | -0.161 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)