# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--25_11:18:40-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,102 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **42** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 11:18:40 | Peradeniya (Mahaweli Ganga) | 2.30 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:18:38 | Peradeniya (Mahaweli Ganga) | 2.30 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:17:59 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:17:11 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:13:13 | Panadugama (Nilwala Ganga) | 3.99 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-25 11:09:41 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 11:09:14 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | -0.018 |  |
| 2026-12-25 11:09:11 | Rathnapura (Kalu Ganga) | 1.15 | 🟢 Normal | -0.018 |  |
| 2026-12-25 11:07:49 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:07:36 | Giriulla (Maha Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:07:09 | Badalgama (Maha Oya) | 2.43 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:06:31 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:06:07 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:05:58 | Magura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.049 |  |
| 2026-12-25 11:05:35 | Moragaswewa (Deduru Oya) | 1.21 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-25 11:05:22 | Nawalapitiya (Mahaweli Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:05:08 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:04:49 | Manampitiya (Mahaweli Ganga) | 3.30 | 🟡 Alert | 0.353 | 🔺 Rising |
| 2026-12-25 11:04:35 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:04:20 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | -0.023 |  |
| 2026-12-25 11:04:08 | Moraketiya (Walawe Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:04:04 | Thalgahagoda (Nilwala Ganga) | 0.98 | 🟢 Normal | -0.024 |  |
| 2026-12-25 11:04:01 | Baddegama (Gin Ganga) | 2.10 | 🟢 Normal | -0.011 |  |
| 2026-12-25 11:03:41 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:03:40 | Putupaula (Kalu Ganga) | 0.31 | 🟢 Normal | -0.062 |  |
| 2026-12-25 11:03:30 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:03:28 | Weraganthota (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-25 11:02:55 | Thaldena (Mahaweli Ganga) | 1.38 | 🟢 Normal | -0.178 |  |
| 2026-12-25 11:02:53 | Padiyathalawa (Maduru Oya) | 2.39 | 🟢 Normal | 0.978 | 🔺 Rising |
| 2026-12-25 11:02:49 | Katharagama (Menik Ganga) | 0.25 | 🟢 Normal | -0.011 |  |
| 2026-12-25 11:02:47 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-25 11:02:46 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-25 11:02:44 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:02:26 | Glencourse (Kelani Ganga) | 9.11 | 🟢 Normal | -0.033 |  |
| 2026-12-25 11:02:15 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:02:12 | Ellagawa (Kalu Ganga) | 4.66 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:01:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.78 | 🟢 Normal | -0.020 |  |
| 2026-12-25 11:01:19 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:01:16 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:00:19 | Nakkala (Kumbukkan Oya) | 2.05 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-25 11:00:05 | Siyambalanduwa (Heda Oya) | 2.18 | 🟢 Normal | -0.319 |  |
| 2026-12-25 10:58:06 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-25 11:04:49 | Manampitiya (Mahaweli Ganga) | 3.30 | 🟡 Alert | 0.353 | 🔺 Rising |
| 2026-12-25 11:02:53 | Padiyathalawa (Maduru Oya) | 2.39 | 🟢 Normal | 0.978 | 🔺 Rising |
| 2026-12-25 11:00:19 | Nakkala (Kumbukkan Oya) | 2.05 | 🟢 Normal | 0.090 | 🔺 Rising |
| 2026-12-25 11:03:28 | Weraganthota (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.086 | 🔺 Rising |
| 2026-12-25 11:02:46 | Deraniyagala (Kelani Ganga) | 0.51 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-25 11:02:47 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-25 11:09:41 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-25 11:05:35 | Moragaswewa (Deduru Oya) | 1.21 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-25 11:13:13 | Panadugama (Nilwala Ganga) | 3.99 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-25 11:02:15 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:05:22 | Nawalapitiya (Mahaweli Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:04:35 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:07:36 | Giriulla (Maha Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:03:30 | Galgamuwa (Mee Oya) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:06:07 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:03:41 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:02:12 | Ellagawa (Kalu Ganga) | 4.66 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:05:08 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:04:08 | Moraketiya (Walawe Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:02:44 | Dunamale (Aththanagalu Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:07:09 | Badalgama (Maha Oya) | 2.43 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:06:31 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:17:59 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:18:40 | Peradeniya (Mahaweli Ganga) | 2.30 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:07:49 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:01:19 | Kuda Oya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:01:16 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-25 11:04:01 | Baddegama (Gin Ganga) | 2.10 | 🟢 Normal | -0.011 |  |
| 2026-12-25 11:02:49 | Katharagama (Menik Ganga) | 0.25 | 🟢 Normal | -0.011 |  |
| 2026-12-25 11:09:14 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | -0.018 |  |
| 2026-12-25 11:09:11 | Rathnapura (Kalu Ganga) | 1.15 | 🟢 Normal | -0.018 |  |
| 2026-12-25 11:01:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.78 | 🟢 Normal | -0.020 |  |
| 2026-12-25 11:04:20 | Pitabeddara (Nilwala Ganga) | 1.15 | 🟢 Normal | -0.023 |  |
| 2026-12-25 11:04:04 | Thalgahagoda (Nilwala Ganga) | 0.98 | 🟢 Normal | -0.024 |  |
| 2026-12-25 11:02:26 | Glencourse (Kelani Ganga) | 9.11 | 🟢 Normal | -0.033 |  |
| 2026-12-25 11:05:58 | Magura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.049 |  |
| 2026-12-25 11:03:40 | Putupaula (Kalu Ganga) | 0.31 | 🟢 Normal | -0.062 |  |
| 2026-12-25 11:02:55 | Thaldena (Mahaweli Ganga) | 1.38 | 🟢 Normal | -0.178 |  |
| 2026-12-25 11:00:05 | Siyambalanduwa (Heda Oya) | 2.18 | 🟢 Normal | -0.319 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)