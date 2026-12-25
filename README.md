# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--25_18:20:04-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,375 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **43** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 18:20:04 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:17:50 | Padiyathalawa (Maduru Oya) | 3.50 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:12:04 | Baddegama (Gin Ganga) | 1.83 | 🟢 Normal | -0.032 |  |
| 2026-12-25 18:09:46 | Panadugama (Nilwala Ganga) | 3.65 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:09:45 | Panadugama (Nilwala Ganga) | 3.65 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:09:45 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | -54.000 |  |
| 2026-12-25 18:09:43 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | -54.000 |  |
| 2026-12-25 18:09:41 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | -54.000 |  |
| 2026-12-25 18:08:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.48 | 🟢 Normal | -0.093 |  |
| 2026-12-25 18:07:58 | Thaldena (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-25 18:07:40 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-25 18:06:34 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-25 18:06:23 | Siyambalanduwa (Heda Oya) | 2.95 | 🟢 Normal | 0.384 | 🔺 Rising |
| 2026-12-25 18:06:22 | Panadugama (Nilwala Ganga) | 3.65 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:05:35 | Magura (Kalu Ganga) | 1.90 | 🟢 Normal | 0.189 | 🔺 Rising |
| 2026-12-25 18:05:12 | Galgamuwa (Mee Oya) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:05:02 | Weraganthota (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-25 18:04:51 | Pitabeddara (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.021 |  |
| 2026-12-25 18:04:34 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | -0.111 |  |
| 2026-12-25 18:04:24 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-25 18:04:04 | Katharagama (Menik Ganga) | 0.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:03:59 | Urawa (Nilwala Ganga) | 0.79 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-25 18:03:16 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.090 |  |
| 2026-12-25 18:03:14 | Manampitiya (Mahaweli Ganga) | 3.65 | 🟡 Alert | -0.021 |  |
| 2026-12-25 18:02:54 | Glencourse (Kelani Ganga) | 9.13 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-25 18:02:53 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-25 18:02:50 | Badalgama (Maha Oya) | 2.39 | 🟢 Normal | -0.011 |  |
| 2026-12-25 18:02:39 | Thalgahagoda (Nilwala Ganga) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-25 18:02:34 | Giriulla (Maha Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:02:34 | Rathnapura (Kalu Ganga) | 1.14 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 18:02:31 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | -0.053 |  |
| 2026-12-25 18:02:25 | Ellagawa (Kalu Ganga) | 4.73 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-25 18:02:16 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:01:50 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-25 18:01:47 | Nakkala (Kumbukkan Oya) | 1.66 | 🟢 Normal | -0.040 |  |
| 2026-12-25 18:01:39 | Kithulgala (Kelani Ganga) | 1.63 | 🟢 Normal | -0.106 |  |
| 2026-12-25 18:01:38 | Peradeniya (Mahaweli Ganga) | 2.10 | 🟢 Normal | -0.052 |  |
| 2026-12-25 18:01:35 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:01:33 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:01:15 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:01:09 | Moragaswewa (Deduru Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:00:52 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-25 18:00:48 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 18:03:14 | Manampitiya (Mahaweli Ganga) | 3.65 | 🟡 Alert | -0.021 |  |
| 2026-12-25 18:06:23 | Siyambalanduwa (Heda Oya) | 2.95 | 🟢 Normal | 0.384 | 🔺 Rising |
| 2026-12-25 18:05:35 | Magura (Kalu Ganga) | 1.90 | 🟢 Normal | 0.189 | 🔺 Rising |
| 2026-12-25 18:05:02 | Weraganthota (Mahaweli Ganga) | 1.34 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-25 18:07:58 | Thaldena (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-25 18:04:24 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-25 18:02:25 | Ellagawa (Kalu Ganga) | 4.73 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-25 18:02:54 | Glencourse (Kelani Ganga) | 9.13 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-25 18:01:50 | Nawalapitiya (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-25 18:07:40 | Horowpothana (Yan Oya) | 2.25 | 🟢 Normal | 0.016 | 🔺 Rising |
| 2026-12-25 18:03:59 | Urawa (Nilwala Ganga) | 0.79 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-25 18:06:34 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-25 18:02:53 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-25 18:02:34 | Rathnapura (Kalu Ganga) | 1.14 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 18:01:09 | Moragaswewa (Deduru Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:01:33 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:02:34 | Giriulla (Maha Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:05:12 | Galgamuwa (Mee Oya) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:02:16 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:09:46 | Panadugama (Nilwala Ganga) | 3.65 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:17:50 | Padiyathalawa (Maduru Oya) | 3.50 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:01:35 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:20:04 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:04:04 | Katharagama (Menik Ganga) | 0.25 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:00:48 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:01:15 | Thanamalwila (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:02:39 | Thalgahagoda (Nilwala Ganga) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-25 18:00:52 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-25 18:02:50 | Badalgama (Maha Oya) | 2.39 | 🟢 Normal | -0.011 |  |
| 2026-12-25 18:04:51 | Pitabeddara (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.021 |  |
| 2026-12-25 18:12:04 | Baddegama (Gin Ganga) | 1.83 | 🟢 Normal | -0.032 |  |
| 2026-12-25 18:01:47 | Nakkala (Kumbukkan Oya) | 1.66 | 🟢 Normal | -0.040 |  |
| 2026-12-25 18:01:38 | Peradeniya (Mahaweli Ganga) | 2.10 | 🟢 Normal | -0.052 |  |
| 2026-12-25 18:02:31 | Putupaula (Kalu Ganga) | 0.55 | 🟢 Normal | -0.053 |  |
| 2026-12-25 18:03:16 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.090 |  |
| 2026-12-25 18:08:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.48 | 🟢 Normal | -0.093 |  |
| 2026-12-25 18:01:39 | Kithulgala (Kelani Ganga) | 1.63 | 🟢 Normal | -0.106 |  |
| 2026-12-25 18:04:34 | Kuda Oya (Kirindi Oya) | 1.39 | 🟢 Normal | -0.111 |  |
| 2026-12-25 18:09:45 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | -54.000 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)