# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--09_07:27:42-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **337,625 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🔴 Moragaswewa — Major Flood; 🟠 Padiyathalawa — Minor Flood; 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Horowpothana — Alert…
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 07:27:42 | Padiyathalawa (Maduru Oya) | 5.25 | 🟠 Minor Flood | 1.276 | 🔺 Rising |
| 2026-12-09 07:17:08 | Rathnapura (Kalu Ganga) | 2.14 | 🟢 Normal | -0.032 |  |
| 2026-12-09 07:16:21 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-09 07:13:58 | Katharagama (Menik Ganga) | 1.69 | 🟢 Normal | -0.053 |  |
| 2026-12-09 07:11:42 | Dunamale (Aththanagalu Oya) | 2.70 | 🟢 Normal | -0.017 |  |
| 2026-12-09 07:10:51 | Weraganthota (Mahaweli Ganga) | 4.50 | 🟢 Normal | 0.300 | 🔺 Rising |
| 2026-12-09 07:08:06 | Horowpothana (Yan Oya) | 7.22 | 🟡 Alert | 0.018 | 🔺 Rising |
| 2026-12-09 07:07:37 | Glencourse (Kelani Ganga) | 11.24 | 🟢 Normal | -0.065 |  |
| 2026-12-09 07:06:28 | Baddegama (Gin Ganga) | 1.75 | 🟢 Normal | -0.009 |  |
| 2026-12-09 07:06:16 | Badalgama (Maha Oya) | 4.79 | 🟢 Normal | -0.010 |  |
| 2026-12-09 07:05:19 | Nakkala (Kumbukkan Oya) | 3.60 | 🟢 Normal | -0.076 |  |
| 2026-12-09 07:04:59 | Magura (Kalu Ganga) | 1.71 | 🟢 Normal | -0.010 |  |
| 2026-12-09 07:04:58 | Norwood (Kelani Ganga) | 1.02 | 🟢 Normal | -0.010 |  |
| 2026-12-09 07:04:57 | Thanamalwila (Kirindi Oya) | 1.88 | 🟢 Normal | -0.021 |  |
| 2026-12-09 07:04:50 | Peradeniya (Mahaweli Ganga) | 4.20 | 🟢 Normal | -0.093 |  |
| 2026-12-09 07:04:35 | Holombuwa (Kelani Ganga) | 1.65 | 🟢 Normal | -0.034 |  |
| 2026-12-09 07:04:20 | Galgamuwa (Mee Oya) | 5.82 | 🟡 Alert | 0.000 |  |
| 2026-12-09 07:04:06 | Thaldena (Mahaweli Ganga) | 2.05 | 🟢 Normal | -0.102 |  |
| 2026-12-09 07:04:01 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | -0.048 |  |
| 2026-12-09 07:03:23 | Panadugama (Nilwala Ganga) | 4.73 | 🟢 Normal | -0.055 |  |
| 2026-12-09 07:03:23 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.155 |  |
| 2026-12-09 07:03:12 | Wellawaya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-09 07:03:06 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | -0.048 |  |
| 2026-12-09 07:02:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.85 | 🟢 Normal | -0.105 |  |
| 2026-12-09 07:02:38 | Siyambalanduwa (Heda Oya) | 2.45 | 🟢 Normal | -0.010 |  |
| 2026-12-09 07:02:36 | Hanwella (Kelani Ganga) | 2.99 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-09 07:02:35 | Deraniyagala (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-09 07:02:21 | Ellagawa (Kalu Ganga) | 5.53 | 🟢 Normal | -0.010 |  |
| 2026-12-09 07:02:20 | Moraketiya (Walawe Ganga) | 2.55 | 🟢 Normal | 0.197 | 🔺 Rising |
| 2026-12-09 07:02:18 | Thanthirimale (Malwathu Oya) | 4.87 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-09 07:02:12 | Kuda Oya (Kirindi Oya) | 1.96 | 🟢 Normal | -0.131 |  |
| 2026-12-09 07:01:57 | Manampitiya (Mahaweli Ganga) | 5.50 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-09 07:01:56 | Giriulla (Maha Oya) | 3.87 | 🟢 Normal | -0.062 |  |
| 2026-12-09 07:01:54 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | -0.010 |  |
| 2026-12-09 07:01:32 | Nawalapitiya (Mahaweli Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-09 07:01:25 | Pitabeddara (Nilwala Ganga) | 1.56 | 🟢 Normal | -0.011 |  |
| 2026-12-09 07:01:11 | Moragaswewa (Deduru Oya) | 7.85 | 🔴 Major Flood | 0.052 | 🔺 Rising |
| 2026-12-09 07:00:48 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.093 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-09 07:01:11 | Moragaswewa (Deduru Oya) | 7.85 | 🔴 Major Flood | 0.052 | 🔺 Rising |
| 2026-12-09 07:27:42 | Padiyathalawa (Maduru Oya) | 5.25 | 🟠 Minor Flood | 1.276 | 🔺 Rising |
| 2026-12-09 07:01:57 | Manampitiya (Mahaweli Ganga) | 5.50 | 🟠 Minor Flood | 0.010 | 🔺 Rising |
| 2026-12-09 07:03:06 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | -0.048 |  |
| 2026-12-09 07:08:06 | Horowpothana (Yan Oya) | 7.22 | 🟡 Alert | 0.018 | 🔺 Rising |
| 2026-12-09 07:04:20 | Galgamuwa (Mee Oya) | 5.82 | 🟡 Alert | 0.000 |  |
| 2026-12-09 07:10:51 | Weraganthota (Mahaweli Ganga) | 4.50 | 🟢 Normal | 0.300 | 🔺 Rising |
| 2026-12-09 07:02:20 | Moraketiya (Walawe Ganga) | 2.55 | 🟢 Normal | 0.197 | 🔺 Rising |
| 2026-12-09 07:02:18 | Thanthirimale (Malwathu Oya) | 4.87 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-09 07:02:36 | Hanwella (Kelani Ganga) | 2.99 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-09 07:03:12 | Wellawaya (Kirindi Oya) | 1.63 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-09 07:01:32 | Nawalapitiya (Mahaweli Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-09 07:02:35 | Deraniyagala (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-09 06:03:18 | Thawalama (Gin Ganga) | 1.91 | 🟢 Normal | 0.000 |  |
| 2026-12-09 07:16:21 | Urawa (Nilwala Ganga) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-09 07:06:28 | Baddegama (Gin Ganga) | 1.75 | 🟢 Normal | -0.009 |  |
| 2026-12-09 07:04:59 | Magura (Kalu Ganga) | 1.71 | 🟢 Normal | -0.010 |  |
| 2026-12-09 07:02:21 | Ellagawa (Kalu Ganga) | 5.53 | 🟢 Normal | -0.010 |  |
| 2026-12-09 07:06:16 | Badalgama (Maha Oya) | 4.79 | 🟢 Normal | -0.010 |  |
| 2026-12-09 07:04:58 | Norwood (Kelani Ganga) | 1.02 | 🟢 Normal | -0.010 |  |
| 2026-12-09 07:02:38 | Siyambalanduwa (Heda Oya) | 2.45 | 🟢 Normal | -0.010 |  |
| 2026-12-09 07:01:54 | Yaka Wewa (Ma Oya) | 0.64 | 🟢 Normal | -0.010 |  |
| 2026-12-09 07:01:25 | Pitabeddara (Nilwala Ganga) | 1.56 | 🟢 Normal | -0.011 |  |
| 2026-12-09 07:11:42 | Dunamale (Aththanagalu Oya) | 2.70 | 🟢 Normal | -0.017 |  |
| 2026-12-09 07:04:57 | Thanamalwila (Kirindi Oya) | 1.88 | 🟢 Normal | -0.021 |  |
| 2026-12-09 07:17:08 | Rathnapura (Kalu Ganga) | 2.14 | 🟢 Normal | -0.032 |  |
| 2026-12-09 07:04:35 | Holombuwa (Kelani Ganga) | 1.65 | 🟢 Normal | -0.034 |  |
| 2026-12-09 07:04:01 | Kithulgala (Kelani Ganga) | 1.83 | 🟢 Normal | -0.048 |  |
| 2026-12-09 07:13:58 | Katharagama (Menik Ganga) | 1.69 | 🟢 Normal | -0.053 |  |
| 2026-12-09 07:03:23 | Panadugama (Nilwala Ganga) | 4.73 | 🟢 Normal | -0.055 |  |
| 2026-12-09 07:01:56 | Giriulla (Maha Oya) | 3.87 | 🟢 Normal | -0.062 |  |
| 2026-12-09 07:07:37 | Glencourse (Kelani Ganga) | 11.24 | 🟢 Normal | -0.065 |  |
| 2026-12-09 07:05:19 | Nakkala (Kumbukkan Oya) | 3.60 | 🟢 Normal | -0.076 |  |
| 2026-12-09 07:00:48 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.093 |  |
| 2026-12-09 07:04:50 | Peradeniya (Mahaweli Ganga) | 4.20 | 🟢 Normal | -0.093 |  |
| 2026-12-09 07:04:06 | Thaldena (Mahaweli Ganga) | 2.05 | 🟢 Normal | -0.102 |  |
| 2026-12-09 07:02:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.85 | 🟢 Normal | -0.105 |  |
| 2026-12-09 07:02:12 | Kuda Oya (Kirindi Oya) | 1.96 | 🟢 Normal | -0.131 |  |
| 2026-12-09 07:03:23 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.155 |  |

## River Water Level Charts by Station

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)