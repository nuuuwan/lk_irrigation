# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_20:19:00-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,524 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Panadugama — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 20:19:00 | Horowpothana (Yan Oya) | 3.54 | 🟢 Normal | 0.404 | 🔺 Rising |
| 2026-12-05 20:16:40 | Giriulla (Maha Oya) | 1.81 | 🟢 Normal | 0.000 |  |
| 2026-12-05 20:11:22 | Magura (Kalu Ganga) | 2.45 | 🟢 Normal | -0.048 |  |
| 2026-12-05 20:09:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.81 | 🟢 Normal | -0.031 |  |
| 2026-12-05 20:08:08 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-05 20:07:40 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-05 20:07:19 | Thaldena (Mahaweli Ganga) | 1.32 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-05 20:06:57 | Rathnapura (Kalu Ganga) | 1.51 | 🟢 Normal | -0.022 |  |
| 2026-12-05 20:06:41 | Moragaswewa (Deduru Oya) | 2.43 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-05 20:06:20 | Peradeniya (Mahaweli Ganga) | 2.90 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-05 20:05:50 | Panadugama (Nilwala Ganga) | 5.10 | 🟡 Alert | 0.019 | 🔺 Rising |
| 2026-12-05 20:05:41 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.116 | 🔺 Rising |
| 2026-12-05 20:05:41 | Baddegama (Gin Ganga) | 2.40 | 🟢 Normal | -0.031 |  |
| 2026-12-05 20:05:22 | Padiyathalawa (Maduru Oya) | 3.95 | 🟢 Normal | 0.195 | 🔺 Rising |
| 2026-12-05 20:05:14 | Putupaula (Kalu Ganga) | 1.18 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-05 20:05:13 | Urawa (Nilwala Ganga) | 1.55 | 🟢 Normal | -0.022 |  |
| 2026-12-05 20:05:12 | Giriulla (Maha Oya) | 1.81 | 🟢 Normal | 0.000 |  |
| 2026-12-05 20:04:46 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | -0.272 |  |
| 2026-12-05 20:04:40 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | -0.019 |  |
| 2026-12-05 20:04:35 | Ellagawa (Kalu Ganga) | 5.15 | 🟢 Normal | -0.051 |  |
| 2026-12-05 20:04:14 | Badalgama (Maha Oya) | 2.75 | 🟢 Normal | 0.000 |  |
| 2026-12-05 20:04:13 | Deraniyagala (Kelani Ganga) | 0.46 | 🟢 Normal | -0.021 |  |
| 2026-12-05 20:04:07 | Nakkala (Kumbukkan Oya) | 1.68 | 🟢 Normal | 0.114 | 🔺 Rising |
| 2026-12-05 20:03:56 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-05 20:03:53 | Siyambalanduwa (Heda Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-05 20:03:51 | Siyambalanduwa (Heda Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-05 20:03:44 | Pitabeddara (Nilwala Ganga) | 2.02 | 🟢 Normal | -0.769 |  |
| 2026-12-05 20:03:19 | Thalgahagoda (Nilwala Ganga) | 1.51 | 🟡 Alert | 0.000 |  |
| 2026-12-05 20:03:19 | Glencourse (Kelani Ganga) | 9.90 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 20:02:36 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 20:02:19 | Wellawaya (Kirindi Oya) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-05 20:02:13 | Hanwella (Kelani Ganga) | 1.68 | 🟢 Normal | -0.020 |  |
| 2026-12-05 20:02:10 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-05 20:02:07 | Thawalama (Gin Ganga) | 2.18 | 🟢 Normal | -0.021 |  |
| 2026-12-05 20:01:42 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 20:01:32 | Manampitiya (Mahaweli Ganga) | 3.10 | 🟡 Alert | 0.042 | 🔺 Rising |
| 2026-12-05 20:00:53 | Thanamalwila (Kirindi Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-05 20:00:44 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 20:01:32 | Manampitiya (Mahaweli Ganga) | 3.10 | 🟡 Alert | 0.042 | 🔺 Rising |
| 2026-12-05 20:05:50 | Panadugama (Nilwala Ganga) | 5.10 | 🟡 Alert | 0.019 | 🔺 Rising |
| 2026-12-05 20:03:19 | Thalgahagoda (Nilwala Ganga) | 1.51 | 🟡 Alert | 0.000 |  |
| 2026-12-05 18:04:04 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 1.410 | 🔺 Rising |
| 2026-12-05 20:19:00 | Horowpothana (Yan Oya) | 3.54 | 🟢 Normal | 0.404 | 🔺 Rising |
| 2026-12-05 20:05:22 | Padiyathalawa (Maduru Oya) | 3.95 | 🟢 Normal | 0.195 | 🔺 Rising |
| 2026-12-05 20:05:41 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.116 | 🔺 Rising |
| 2026-12-05 20:04:07 | Nakkala (Kumbukkan Oya) | 1.68 | 🟢 Normal | 0.114 | 🔺 Rising |
| 2026-12-05 20:07:19 | Thaldena (Mahaweli Ganga) | 1.32 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-05 20:06:41 | Moragaswewa (Deduru Oya) | 2.43 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-05 20:06:20 | Peradeniya (Mahaweli Ganga) | 2.90 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-05 20:08:08 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-05 20:05:14 | Putupaula (Kalu Ganga) | 1.18 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-05 20:03:19 | Glencourse (Kelani Ganga) | 9.90 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-05 20:02:36 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 20:02:10 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-05 20:01:42 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 20:16:40 | Giriulla (Maha Oya) | 1.81 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:09:42 | Galgamuwa (Mee Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-05 20:00:44 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-05 20:03:53 | Siyambalanduwa (Heda Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-05 20:07:40 | Dunamale (Aththanagalu Oya) | 2.00 | 🟢 Normal | 0.000 |  |
| 2026-12-05 20:04:14 | Badalgama (Maha Oya) | 2.75 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:05:19 | Thanthirimale (Malwathu Oya) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-05 20:03:56 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-05 20:00:53 | Thanamalwila (Kirindi Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-05 20:02:19 | Wellawaya (Kirindi Oya) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-05 20:04:40 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | -0.019 |  |
| 2026-12-05 20:02:13 | Hanwella (Kelani Ganga) | 1.68 | 🟢 Normal | -0.020 |  |
| 2026-12-05 20:04:13 | Deraniyagala (Kelani Ganga) | 0.46 | 🟢 Normal | -0.021 |  |
| 2026-12-05 20:02:07 | Thawalama (Gin Ganga) | 2.18 | 🟢 Normal | -0.021 |  |
| 2026-12-05 20:05:13 | Urawa (Nilwala Ganga) | 1.55 | 🟢 Normal | -0.022 |  |
| 2026-12-05 20:06:57 | Rathnapura (Kalu Ganga) | 1.51 | 🟢 Normal | -0.022 |  |
| 2026-12-05 20:09:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.81 | 🟢 Normal | -0.031 |  |
| 2026-12-05 20:05:41 | Baddegama (Gin Ganga) | 2.40 | 🟢 Normal | -0.031 |  |
| 2026-12-05 20:11:22 | Magura (Kalu Ganga) | 2.45 | 🟢 Normal | -0.048 |  |
| 2026-12-05 20:04:35 | Ellagawa (Kalu Ganga) | 5.15 | 🟢 Normal | -0.051 |  |
| 2026-12-05 20:04:46 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | -0.272 |  |
| 2026-12-05 20:03:44 | Pitabeddara (Nilwala Ganga) | 2.02 | 🟢 Normal | -0.769 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)