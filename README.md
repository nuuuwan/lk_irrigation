# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--26_06:14:05-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **352,796 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 06:14:05 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.059 |  |
| 2026-12-26 06:12:14 | Baddegama (Gin Ganga) | 2.20 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-26 06:09:56 | Hanwella (Kelani Ganga) | 0.93 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-26 06:09:41 | Weraganthota (Mahaweli Ganga) | -1.01 | 🟢 Normal | -0.195 |  |
| 2026-12-26 06:09:24 | Panadugama (Nilwala Ganga) | 4.17 | 🟢 Normal | 0.142 | 🔺 Rising |
| 2026-12-26 06:09:00 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | -0.009 |  |
| 2026-12-26 06:08:57 | Ellagawa (Kalu Ganga) | 5.18 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-26 06:08:52 | Dunamale (Aththanagalu Oya) | 0.93 | 🟢 Normal | -0.021 |  |
| 2026-12-26 06:08:25 | Moraketiya (Walawe Ganga) | 1.05 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-26 06:07:24 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.058 |  |
| 2026-12-26 06:07:09 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-26 06:06:52 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-26 06:06:43 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-26 06:06:24 | Thaldena (Mahaweli Ganga) | 1.10 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-26 06:05:25 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.66 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-26 06:04:27 | Peradeniya (Mahaweli Ganga) | 1.98 | 🟢 Normal | -0.021 |  |
| 2026-12-26 06:04:04 | Nakkala (Kumbukkan Oya) | 1.84 | 🟢 Normal | -0.031 |  |
| 2026-12-26 06:03:46 | Manampitiya (Mahaweli Ganga) | 3.85 | 🟡 Alert | 0.000 |  |
| 2026-12-26 06:03:17 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.051 |  |
| 2026-12-26 06:03:08 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-26 06:03:06 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-26 06:03:04 | Horowpothana (Yan Oya) | 2.26 | 🟢 Normal | 0.000 |  |
| 2026-12-26 06:02:59 | Siyambalanduwa (Heda Oya) | 3.19 | 🟢 Normal | 0.122 | 🔺 Rising |
| 2026-12-26 06:02:53 | Glencourse (Kelani Ganga) | 9.25 | 🟢 Normal | -0.031 |  |
| 2026-12-26 06:02:07 | Padiyathalawa (Maduru Oya) | 2.30 | 🟢 Normal | -0.101 |  |
| 2026-12-26 06:02:03 | Moragaswewa (Deduru Oya) | 1.20 | 🟢 Normal | -0.020 |  |
| 2026-12-26 06:02:02 | Kithulgala (Kelani Ganga) | 1.18 | 🟢 Normal | -0.055 |  |
| 2026-12-26 06:01:41 | Nawalapitiya (Mahaweli Ganga) | 1.11 | 🟢 Normal | -0.041 |  |
| 2026-12-26 06:01:32 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | -0.031 |  |
| 2026-12-26 06:01:23 | Putupaula (Kalu Ganga) | 0.86 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-26 06:01:22 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-26 06:01:07 | Rathnapura (Kalu Ganga) | 1.98 | 🟢 Normal | -0.083 |  |
| 2026-12-26 06:00:47 | Magura (Kalu Ganga) | 2.60 | 🟢 Normal | -0.032 |  |
| 2026-12-26 06:00:21 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.052 |  |
| 2026-12-26 05:58:22 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.012 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-26 06:03:46 | Manampitiya (Mahaweli Ganga) | 3.85 | 🟡 Alert | 0.000 |  |
| 2026-12-26 06:09:24 | Panadugama (Nilwala Ganga) | 4.17 | 🟢 Normal | 0.142 | 🔺 Rising |
| 2026-12-26 06:02:59 | Siyambalanduwa (Heda Oya) | 3.19 | 🟢 Normal | 0.122 | 🔺 Rising |
| 2026-12-26 06:06:24 | Thaldena (Mahaweli Ganga) | 1.10 | 🟢 Normal | 0.110 | 🔺 Rising |
| 2026-12-26 06:08:57 | Ellagawa (Kalu Ganga) | 5.18 | 🟢 Normal | 0.109 | 🔺 Rising |
| 2026-12-26 06:01:23 | Putupaula (Kalu Ganga) | 0.86 | 🟢 Normal | 0.046 | 🔺 Rising |
| 2026-12-26 06:08:25 | Moraketiya (Walawe Ganga) | 1.05 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-26 06:09:56 | Hanwella (Kelani Ganga) | 0.93 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-26 06:12:14 | Baddegama (Gin Ganga) | 2.20 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-26 06:06:52 | Badalgama (Maha Oya) | 2.42 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-26 05:58:22 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-26 06:05:25 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.66 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-26 05:02:38 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-26 06:03:06 | Giriulla (Maha Oya) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-26 06:03:04 | Horowpothana (Yan Oya) | 2.26 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:05:12 | Galgamuwa (Mee Oya) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-26 06:03:08 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-26 06:06:43 | Katharagama (Menik Ganga) | 0.28 | 🟢 Normal | 0.000 |  |
| 2026-12-26 06:07:09 | Holombuwa (Kelani Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-25 18:00:48 | Thanthirimale (Malwathu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-26 06:01:22 | Kuda Oya (Kirindi Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-26 05:06:57 | Thanamalwila (Kirindi Oya) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-26 06:09:00 | Norwood (Kelani Ganga) | 0.69 | 🟢 Normal | -0.009 |  |
| 2026-12-26 06:02:03 | Moragaswewa (Deduru Oya) | 1.20 | 🟢 Normal | -0.020 |  |
| 2026-12-26 06:04:27 | Peradeniya (Mahaweli Ganga) | 1.98 | 🟢 Normal | -0.021 |  |
| 2026-12-26 06:08:52 | Dunamale (Aththanagalu Oya) | 0.93 | 🟢 Normal | -0.021 |  |
| 2026-12-26 06:02:53 | Glencourse (Kelani Ganga) | 9.25 | 🟢 Normal | -0.031 |  |
| 2026-12-26 06:04:04 | Nakkala (Kumbukkan Oya) | 1.84 | 🟢 Normal | -0.031 |  |
| 2026-12-26 06:01:32 | Thawalama (Gin Ganga) | 1.90 | 🟢 Normal | -0.031 |  |
| 2026-12-26 06:00:47 | Magura (Kalu Ganga) | 2.60 | 🟢 Normal | -0.032 |  |
| 2026-12-26 06:01:41 | Nawalapitiya (Mahaweli Ganga) | 1.11 | 🟢 Normal | -0.041 |  |
| 2026-12-26 06:03:17 | Deraniyagala (Kelani Ganga) | 0.43 | 🟢 Normal | -0.051 |  |
| 2026-12-26 06:00:21 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.052 |  |
| 2026-12-26 06:02:02 | Kithulgala (Kelani Ganga) | 1.18 | 🟢 Normal | -0.055 |  |
| 2026-12-26 06:07:24 | Urawa (Nilwala Ganga) | 1.12 | 🟢 Normal | -0.058 |  |
| 2026-12-26 06:14:05 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.059 |  |
| 2026-12-26 06:01:07 | Rathnapura (Kalu Ganga) | 1.98 | 🟢 Normal | -0.083 |  |
| 2026-12-26 06:02:07 | Padiyathalawa (Maduru Oya) | 2.30 | 🟢 Normal | -0.101 |  |
| 2026-12-26 06:09:41 | Weraganthota (Mahaweli Ganga) | -1.01 | 🟢 Normal | -0.195 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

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

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)