# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--15_21:08:41-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,527 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 21:08:41 | Holombuwa (Kelani Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-15 21:08:29 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.34 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-15 21:08:28 | Giriulla (Maha Oya) | 2.21 | 🟢 Normal | -0.019 |  |
| 2026-12-15 21:06:39 | Glencourse (Kelani Ganga) | 10.81 | 🟢 Normal | 0.360 | 🔺 Rising |
| 2026-12-15 21:06:31 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-15 21:06:27 | Padiyathalawa (Maduru Oya) | 1.27 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-15 21:06:02 | Panadugama (Nilwala Ganga) | 4.59 | 🟢 Normal | -0.069 |  |
| 2026-12-15 21:05:54 | Baddegama (Gin Ganga) | 2.18 | 🟢 Normal | -0.011 |  |
| 2026-12-15 21:05:06 | Badalgama (Maha Oya) | 3.37 | 🟢 Normal | -0.051 |  |
| 2026-12-15 21:05:02 | Hanwella (Kelani Ganga) | 2.90 | 🟢 Normal | -0.010 |  |
| 2026-12-15 21:04:52 | Manampitiya (Mahaweli Ganga) | 3.12 | 🟡 Alert | 0.000 |  |
| 2026-12-15 21:04:47 | Deraniyagala (Kelani Ganga) | 1.29 | 🟢 Normal | -0.050 |  |
| 2026-12-15 21:03:49 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | -0.020 |  |
| 2026-12-15 21:03:17 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 21:03:11 | Katharagama (Menik Ganga) | -0.03 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 21:03:06 | Moragaswewa (Deduru Oya) | 3.38 | 🟢 Normal | -0.060 |  |
| 2026-12-15 21:03:05 | Pitabeddara (Nilwala Ganga) | 1.24 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-15 21:02:48 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-15 21:02:45 | Urawa (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-15 21:02:40 | Magura (Kalu Ganga) | 1.75 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-15 21:02:35 | Dunamale (Aththanagalu Oya) | 2.30 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-15 21:02:30 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-15 21:02:26 | Siyambalanduwa (Heda Oya) | 1.13 | 🟢 Normal | -0.012 |  |
| 2026-12-15 21:02:22 | Thaldena (Mahaweli Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-15 21:02:21 | Peradeniya (Mahaweli Ganga) | 3.35 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-15 21:02:15 | Horowpothana (Yan Oya) | 2.42 | 🟢 Normal | -0.010 |  |
| 2026-12-15 21:02:15 | Moraketiya (Walawe Ganga) | 3.08 | 🟡 Alert | 0.000 |  |
| 2026-12-15 21:02:10 | Thawalama (Gin Ganga) | 2.16 | 🟢 Normal | 0.000 |  |
| 2026-12-15 21:02:07 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.030 |  |
| 2026-12-15 21:02:07 | Rathnapura (Kalu Ganga) | 2.66 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 21:01:57 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | -0.041 |  |
| 2026-12-15 21:01:46 | Putupaula (Kalu Ganga) | 1.22 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-15 21:01:21 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 21:00:19 | Nakkala (Kumbukkan Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-15 21:00:16 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 21:02:15 | Moraketiya (Walawe Ganga) | 3.08 | 🟡 Alert | 0.000 |  |
| 2026-12-15 21:04:52 | Manampitiya (Mahaweli Ganga) | 3.12 | 🟡 Alert | 0.000 |  |
| 2026-12-15 21:06:39 | Glencourse (Kelani Ganga) | 10.81 | 🟢 Normal | 0.360 | 🔺 Rising |
| 2026-12-15 21:02:40 | Magura (Kalu Ganga) | 1.75 | 🟢 Normal | 0.094 | 🔺 Rising |
| 2026-12-15 21:01:46 | Putupaula (Kalu Ganga) | 1.22 | 🟢 Normal | 0.076 | 🔺 Rising |
| 2026-12-15 21:02:35 | Dunamale (Aththanagalu Oya) | 2.30 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-15 21:08:29 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.34 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-15 21:03:05 | Pitabeddara (Nilwala Ganga) | 1.24 | 🟢 Normal | 0.026 | 🔺 Rising |
| 2026-12-15 21:02:21 | Peradeniya (Mahaweli Ganga) | 3.35 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-15 21:02:07 | Rathnapura (Kalu Ganga) | 2.66 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 21:03:11 | Katharagama (Menik Ganga) | -0.03 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 21:06:27 | Padiyathalawa (Maduru Oya) | 1.27 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-15 21:00:16 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-15 21:00:19 | Nakkala (Kumbukkan Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-15 21:03:17 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:04:12 | Galgamuwa (Mee Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-15 21:02:22 | Thaldena (Mahaweli Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-15 21:08:41 | Holombuwa (Kelani Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-15 18:01:30 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-15 21:02:10 | Thawalama (Gin Ganga) | 2.16 | 🟢 Normal | 0.000 |  |
| 2026-12-15 21:02:45 | Urawa (Nilwala Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-15 21:02:48 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-15 21:01:21 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 21:06:31 | Thanamalwila (Kirindi Oya) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-15 21:02:30 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-15 21:05:02 | Hanwella (Kelani Ganga) | 2.90 | 🟢 Normal | -0.010 |  |
| 2026-12-15 21:02:15 | Horowpothana (Yan Oya) | 2.42 | 🟢 Normal | -0.010 |  |
| 2026-12-15 21:05:54 | Baddegama (Gin Ganga) | 2.18 | 🟢 Normal | -0.011 |  |
| 2026-12-15 18:00:11 | Weraganthota (Mahaweli Ganga) | -0.62 | 🟢 Normal | -0.011 |  |
| 2026-12-15 21:02:26 | Siyambalanduwa (Heda Oya) | 1.13 | 🟢 Normal | -0.012 |  |
| 2026-12-15 21:08:28 | Giriulla (Maha Oya) | 2.21 | 🟢 Normal | -0.019 |  |
| 2026-12-15 21:03:49 | Norwood (Kelani Ganga) | 0.92 | 🟢 Normal | -0.020 |  |
| 2026-12-15 21:02:07 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.030 |  |
| 2026-12-15 21:01:57 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | -0.041 |  |
| 2026-12-15 21:04:47 | Deraniyagala (Kelani Ganga) | 1.29 | 🟢 Normal | -0.050 |  |
| 2026-12-15 21:05:06 | Badalgama (Maha Oya) | 3.37 | 🟢 Normal | -0.051 |  |
| 2026-12-15 20:04:05 | Ellagawa (Kalu Ganga) | 7.65 | 🟢 Normal | -0.053 |  |
| 2026-12-15 21:03:06 | Moragaswewa (Deduru Oya) | 3.38 | 🟢 Normal | -0.060 |  |
| 2026-12-15 21:06:02 | Panadugama (Nilwala Ganga) | 4.59 | 🟢 Normal | -0.069 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)