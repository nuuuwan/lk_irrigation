# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--30_17:19:56-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **356,818 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 17:19:56 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 17:14:04 | Thaldena (Mahaweli Ganga) | 1.48 | 🟢 Normal | -0.127 |  |
| 2026-12-30 17:12:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.44 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-30 17:09:40 | Manampitiya (Mahaweli Ganga) | 3.57 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-30 17:08:46 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-30 17:08:25 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 17:07:58 | Padiyathalawa (Maduru Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-30 17:07:09 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | -0.051 |  |
| 2026-12-30 17:06:39 | Ellagawa (Kalu Ganga) | 5.39 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-30 17:06:21 | Weraganthota (Mahaweli Ganga) | 0.49 | 🟢 Normal | 0.354 | 🔺 Rising |
| 2026-12-30 17:06:05 | Kuda Oya (Kirindi Oya) | 1.82 | 🟢 Normal | -0.028 |  |
| 2026-12-30 17:05:53 | Badalgama (Maha Oya) | 2.87 | 🟢 Normal | -0.062 |  |
| 2026-12-30 17:05:29 | Galgamuwa (Mee Oya) | 0.56 | 🟢 Normal | -0.060 |  |
| 2026-12-30 17:05:28 | Putupaula (Kalu Ganga) | 0.64 | 🟢 Normal | 0.105 | 🔺 Rising |
| 2026-12-30 17:05:21 | Katharagama (Menik Ganga) | 0.96 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-30 17:04:52 | Thanthirimale (Malwathu Oya) | 1.49 | 🟢 Normal | -0.019 |  |
| 2026-12-30 17:04:52 | Holombuwa (Kelani Ganga) | 0.52 | 🟢 Normal | -0.032 |  |
| 2026-12-30 17:04:48 | Glencourse (Kelani Ganga) | 9.50 | 🟢 Normal | -0.010 |  |
| 2026-12-30 17:04:35 | Giriulla (Maha Oya) | 1.40 | 🟢 Normal | -0.039 |  |
| 2026-12-30 17:04:26 | Horowpothana (Yan Oya) | 3.12 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-30 17:04:24 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.123 | 🔺 Rising |
| 2026-12-30 17:04:21 | Deraniyagala (Kelani Ganga) | 0.56 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 17:03:39 | Magura (Kalu Ganga) | 1.68 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-30 17:03:33 | Panadugama (Nilwala Ganga) | 3.21 | 🟢 Normal | -0.021 |  |
| 2026-12-30 17:03:29 | Hanwella (Kelani Ganga) | 1.51 | 🟢 Normal | -0.089 |  |
| 2026-12-30 17:03:26 | Rathnapura (Kalu Ganga) | 2.51 | 🟢 Normal | -0.042 |  |
| 2026-12-30 17:03:09 | Thalgahagoda (Nilwala Ganga) | 0.48 | 🟢 Normal | -0.021 |  |
| 2026-12-30 17:03:02 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-30 17:02:55 | Norwood (Kelani Ganga) | 1.23 | 🟢 Normal | -0.075 |  |
| 2026-12-30 17:02:47 | Moragaswewa (Deduru Oya) | 1.00 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 17:02:47 | Dunamale (Aththanagalu Oya) | 1.23 | 🟢 Normal | -0.135 |  |
| 2026-12-30 17:02:28 | Siyambalanduwa (Heda Oya) | 1.91 | 🟢 Normal | -0.061 |  |
| 2026-12-30 17:02:06 | Moraketiya (Walawe Ganga) | 3.75 | 🟡 Alert | 0.000 |  |
| 2026-12-30 17:02:00 | Pitabeddara (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-30 17:01:41 | Wellawaya (Kirindi Oya) | 1.50 | 🟢 Normal | -0.051 |  |
| 2026-12-30 17:01:30 | Thanamalwila (Kirindi Oya) | 1.95 | 🟢 Normal | -0.050 |  |
| 2026-12-30 17:01:15 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | -0.020 |  |
| 2026-12-30 17:01:11 | Baddegama (Gin Ganga) | 1.35 | 🟢 Normal | -0.011 |  |
| 2026-12-30 17:00:16 | Nakkala (Kumbukkan Oya) | 1.87 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-30 17:09:40 | Manampitiya (Mahaweli Ganga) | 3.57 | 🟡 Alert | 0.010 | 🔺 Rising |
| 2026-12-30 17:02:06 | Moraketiya (Walawe Ganga) | 3.75 | 🟡 Alert | 0.000 |  |
| 2026-12-30 17:06:21 | Weraganthota (Mahaweli Ganga) | 0.49 | 🟢 Normal | 0.354 | 🔺 Rising |
| 2026-12-30 17:04:24 | Nagalagam Street (Kelani Ganga) | 0.58 | 🟢 Normal | 0.123 | 🔺 Rising |
| 2026-12-30 17:05:28 | Putupaula (Kalu Ganga) | 0.64 | 🟢 Normal | 0.105 | 🔺 Rising |
| 2026-12-30 17:12:30 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.44 | 🟢 Normal | 0.037 | 🔺 Rising |
| 2026-12-30 17:03:39 | Magura (Kalu Ganga) | 1.68 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-30 17:04:26 | Horowpothana (Yan Oya) | 3.12 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-30 17:05:21 | Katharagama (Menik Ganga) | 0.96 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-30 17:06:39 | Ellagawa (Kalu Ganga) | 5.39 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-30 17:04:21 | Deraniyagala (Kelani Ganga) | 0.56 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 17:02:47 | Moragaswewa (Deduru Oya) | 1.00 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-30 17:03:02 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-30 17:19:56 | Yaka Wewa (Ma Oya) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-30 17:02:00 | Pitabeddara (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-30 17:07:58 | Padiyathalawa (Maduru Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-30 17:08:46 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-30 17:08:25 | Urawa (Nilwala Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-30 17:04:48 | Glencourse (Kelani Ganga) | 9.50 | 🟢 Normal | -0.010 |  |
| 2026-12-30 17:01:11 | Baddegama (Gin Ganga) | 1.35 | 🟢 Normal | -0.011 |  |
| 2026-12-30 17:04:52 | Thanthirimale (Malwathu Oya) | 1.49 | 🟢 Normal | -0.019 |  |
| 2026-12-30 17:00:16 | Nakkala (Kumbukkan Oya) | 1.87 | 🟢 Normal | -0.020 |  |
| 2026-12-30 17:01:15 | Nawalapitiya (Mahaweli Ganga) | 1.17 | 🟢 Normal | -0.020 |  |
| 2026-12-30 17:03:09 | Thalgahagoda (Nilwala Ganga) | 0.48 | 🟢 Normal | -0.021 |  |
| 2026-12-30 17:03:33 | Panadugama (Nilwala Ganga) | 3.21 | 🟢 Normal | -0.021 |  |
| 2026-12-30 17:06:05 | Kuda Oya (Kirindi Oya) | 1.82 | 🟢 Normal | -0.028 |  |
| 2026-12-30 17:04:52 | Holombuwa (Kelani Ganga) | 0.52 | 🟢 Normal | -0.032 |  |
| 2026-12-30 17:04:35 | Giriulla (Maha Oya) | 1.40 | 🟢 Normal | -0.039 |  |
| 2026-12-30 17:03:26 | Rathnapura (Kalu Ganga) | 2.51 | 🟢 Normal | -0.042 |  |
| 2026-12-30 17:01:30 | Thanamalwila (Kirindi Oya) | 1.95 | 🟢 Normal | -0.050 |  |
| 2026-12-30 17:07:09 | Peradeniya (Mahaweli Ganga) | 2.00 | 🟢 Normal | -0.051 |  |
| 2026-12-30 17:01:41 | Wellawaya (Kirindi Oya) | 1.50 | 🟢 Normal | -0.051 |  |
| 2026-12-30 17:05:29 | Galgamuwa (Mee Oya) | 0.56 | 🟢 Normal | -0.060 |  |
| 2026-12-30 17:02:28 | Siyambalanduwa (Heda Oya) | 1.91 | 🟢 Normal | -0.061 |  |
| 2026-12-30 17:05:53 | Badalgama (Maha Oya) | 2.87 | 🟢 Normal | -0.062 |  |
| 2026-12-30 17:02:55 | Norwood (Kelani Ganga) | 1.23 | 🟢 Normal | -0.075 |  |
| 2026-12-30 17:03:29 | Hanwella (Kelani Ganga) | 1.51 | 🟢 Normal | -0.089 |  |
| 2026-12-30 17:14:04 | Thaldena (Mahaweli Ganga) | 1.48 | 🟢 Normal | -0.127 |  |
| 2026-12-30 17:02:47 | Dunamale (Aththanagalu Oya) | 1.23 | 🟢 Normal | -0.135 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)