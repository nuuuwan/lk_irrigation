# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--16_07:29:51-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,878 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **41** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 07:29:51 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:26:19 | Urawa (Nilwala Ganga) | 1.13 | 🟢 Normal | -0.014 |  |
| 2026-12-16 07:13:32 | Horowpothana (Yan Oya) | 2.39 | 🟢 Normal | -0.008 |  |
| 2026-12-16 07:12:48 | Thawalama (Gin Ganga) | 2.05 | 🟢 Normal | -0.041 |  |
| 2026-12-16 07:12:21 | Moraketiya (Walawe Ganga) | 3.10 | 🟡 Alert | -0.023 |  |
| 2026-12-16 07:08:32 | Thaldena (Mahaweli Ganga) | 0.82 | 🟢 Normal | -0.009 |  |
| 2026-12-16 07:07:34 | Glencourse (Kelani Ganga) | 10.83 | 🟢 Normal | -0.093 |  |
| 2026-12-16 07:06:58 | Panadugama (Nilwala Ganga) | 4.46 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:06:45 | Peradeniya (Mahaweli Ganga) | 3.32 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 07:06:40 | Siyambalanduwa (Heda Oya) | 1.04 | 🟢 Normal | -0.009 |  |
| 2026-12-16 07:06:04 | Giriulla (Maha Oya) | 2.09 | 🟢 Normal | 105.882 | 🔺 Rising |
| 2026-12-16 07:05:53 | Katharagama (Menik Ganga) | 0.29 | 🟢 Normal | 0.157 | 🔺 Rising |
| 2026-12-16 07:05:51 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:05:43 | Holombuwa (Kelani Ganga) | 0.82 | 🟢 Normal | -0.010 |  |
| 2026-12-16 07:05:30 | Giriulla (Maha Oya) | 1.09 | 🟢 Normal | 105.882 | 🔺 Rising |
| 2026-12-16 07:05:15 | Hanwella (Kelani Ganga) | 2.95 | 🟢 Normal | -0.109 |  |
| 2026-12-16 07:04:56 | Badalgama (Maha Oya) | 3.25 | 🟢 Normal | -0.021 |  |
| 2026-12-16 07:03:54 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:03:50 | Magura (Kalu Ganga) | 2.11 | 🟢 Normal | -0.031 |  |
| 2026-12-16 07:03:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.60 | 🟢 Normal | 0.171 | 🔺 Rising |
| 2026-12-16 07:03:27 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:03:19 | Ellagawa (Kalu Ganga) | 6.70 | 🟢 Normal | -0.089 |  |
| 2026-12-16 07:03:10 | Deraniyagala (Kelani Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:03:09 | Rathnapura (Kalu Ganga) | 2.33 | 🟢 Normal | -0.060 |  |
| 2026-12-16 07:03:07 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:03:04 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:57 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:49 | Dunamale (Aththanagalu Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:47 | Manampitiya (Mahaweli Ganga) | 2.98 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:41 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:40 | Moragaswewa (Deduru Oya) | 2.69 | 🟢 Normal | -0.060 |  |
| 2026-12-16 07:01:30 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:14 | Galgamuwa (Mee Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:13 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:00:59 | Thanthirimale (Malwathu Oya) | 2.34 | 🟢 Normal | -0.005 |  |
| 2026-12-16 07:00:39 | Weraganthota (Mahaweli Ganga) | -0.89 | 🟢 Normal | -0.054 |  |
| 2026-12-16 07:00:39 | Putupaula (Kalu Ganga) | 1.51 | 🟢 Normal | -0.031 |  |
| 2026-12-16 07:00:27 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:00:14 | Nakkala (Kumbukkan Oya) | 1.37 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:00:08 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | -0.022 |  |
| 2026-12-16 06:59:56 | Dunamale (Aththanagalu Oya) | 2.49 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 07:12:21 | Moraketiya (Walawe Ganga) | 3.10 | 🟡 Alert | -0.023 |  |
| 2026-12-16 07:06:04 | Giriulla (Maha Oya) | 2.09 | 🟢 Normal | 105.882 | 🔺 Rising |
| 2026-12-16 07:03:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.60 | 🟢 Normal | 0.171 | 🔺 Rising |
| 2026-12-16 07:05:53 | Katharagama (Menik Ganga) | 0.29 | 🟢 Normal | 0.157 | 🔺 Rising |
| 2026-12-16 07:06:45 | Peradeniya (Mahaweli Ganga) | 3.32 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 07:01:57 | Kithulgala (Kelani Ganga) | 1.81 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:03:04 | Wellawaya (Kirindi Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:00:14 | Nakkala (Kumbukkan Oya) | 1.37 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:03:07 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:41 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:14 | Galgamuwa (Mee Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:05:51 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:03:10 | Deraniyagala (Kelani Ganga) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:29:51 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:06:58 | Panadugama (Nilwala Ganga) | 4.46 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:13 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:00:27 | Nagalagam Street (Kelani Ganga) | 0.67 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:49 | Dunamale (Aththanagalu Oya) | 2.49 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:47 | Manampitiya (Mahaweli Ganga) | 2.98 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:03:27 | Thalgahagoda (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:03:54 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:01:30 | Thanamalwila (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-16 07:00:59 | Thanthirimale (Malwathu Oya) | 2.34 | 🟢 Normal | -0.005 |  |
| 2026-12-16 07:13:32 | Horowpothana (Yan Oya) | 2.39 | 🟢 Normal | -0.008 |  |
| 2026-12-16 07:08:32 | Thaldena (Mahaweli Ganga) | 0.82 | 🟢 Normal | -0.009 |  |
| 2026-12-16 07:06:40 | Siyambalanduwa (Heda Oya) | 1.04 | 🟢 Normal | -0.009 |  |
| 2026-12-16 07:05:43 | Holombuwa (Kelani Ganga) | 0.82 | 🟢 Normal | -0.010 |  |
| 2026-12-16 07:26:19 | Urawa (Nilwala Ganga) | 1.13 | 🟢 Normal | -0.014 |  |
| 2026-12-16 07:04:56 | Badalgama (Maha Oya) | 3.25 | 🟢 Normal | -0.021 |  |
| 2026-12-16 07:00:08 | Pitabeddara (Nilwala Ganga) | 1.17 | 🟢 Normal | -0.022 |  |
| 2026-12-16 07:00:39 | Putupaula (Kalu Ganga) | 1.51 | 🟢 Normal | -0.031 |  |
| 2026-12-16 07:03:50 | Magura (Kalu Ganga) | 2.11 | 🟢 Normal | -0.031 |  |
| 2026-12-16 07:12:48 | Thawalama (Gin Ganga) | 2.05 | 🟢 Normal | -0.041 |  |
| 2026-12-16 07:00:39 | Weraganthota (Mahaweli Ganga) | -0.89 | 🟢 Normal | -0.054 |  |
| 2026-12-16 07:01:40 | Moragaswewa (Deduru Oya) | 2.69 | 🟢 Normal | -0.060 |  |
| 2026-12-16 07:03:09 | Rathnapura (Kalu Ganga) | 2.33 | 🟢 Normal | -0.060 |  |
| 2026-12-16 07:03:19 | Ellagawa (Kalu Ganga) | 6.70 | 🟢 Normal | -0.089 |  |
| 2026-12-16 07:07:34 | Glencourse (Kelani Ganga) | 10.83 | 🟢 Normal | -0.093 |  |
| 2026-12-16 07:05:15 | Hanwella (Kelani Ganga) | 2.95 | 🟢 Normal | -0.109 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)