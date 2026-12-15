# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--15_14:22:59-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,263 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Moraketiya — Alert; 🟡 Manampitiya — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 14:22:59 | Moraketiya (Walawe Ganga) | 3.07 | 🟡 Alert | 0.000 |  |
| 2026-12-15 14:16:12 | Magura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.009 |  |
| 2026-12-15 14:11:35 | Pitabeddara (Nilwala Ganga) | 1.71 | 🟢 Normal | -0.227 |  |
| 2026-12-15 14:10:30 | Thalgahagoda (Nilwala Ganga) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-15 14:09:03 | Horowpothana (Yan Oya) | 2.46 | 🟢 Normal | 0.000 |  |
| 2026-12-15 14:08:33 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 14:08:15 | Glencourse (Kelani Ganga) | 11.10 | 🟢 Normal | -0.131 |  |
| 2026-12-15 14:07:59 | Holombuwa (Kelani Ganga) | 0.98 | 🟢 Normal | -0.019 |  |
| 2026-12-15 14:06:57 | Katharagama (Menik Ganga) | 0.02 | 🟢 Normal | -0.010 |  |
| 2026-12-15 14:06:45 | Rathnapura (Kalu Ganga) | 3.30 | 🟢 Normal | -0.189 |  |
| 2026-12-15 14:06:40 | Dunamale (Aththanagalu Oya) | 1.88 | 🟢 Normal | -0.041 |  |
| 2026-12-15 14:06:36 | Panadugama (Nilwala Ganga) | 5.10 | 🟡 Alert | -0.114 |  |
| 2026-12-15 14:06:19 | Peradeniya (Mahaweli Ganga) | 3.30 | 🟢 Normal | -0.020 |  |
| 2026-12-15 14:06:08 | Putupaula (Kalu Ganga) | 0.88 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-15 14:06:04 | Urawa (Nilwala Ganga) | 1.28 | 🟢 Normal | -0.034 |  |
| 2026-12-15 14:06:01 | Badalgama (Maha Oya) | 3.91 | 🟢 Normal | -0.119 |  |
| 2026-12-15 14:05:14 | Manampitiya (Mahaweli Ganga) | 3.30 | 🟡 Alert | -0.030 |  |
| 2026-12-15 14:04:46 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | -0.010 |  |
| 2026-12-15 14:04:03 | Thaldena (Mahaweli Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-15 14:03:56 | Kithulgala (Kelani Ganga) | 1.73 | 🟢 Normal | 0.277 | 🔺 Rising |
| 2026-12-15 14:03:54 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-15 14:03:37 | Baddegama (Gin Ganga) | 2.28 | 🟢 Normal | 0.000 |  |
| 2026-12-15 14:03:28 | Thawalama (Gin Ganga) | 2.03 | 🟢 Normal | -0.033 |  |
| 2026-12-15 14:03:24 | Hanwella (Kelani Ganga) | 3.62 | 🟢 Normal | -0.119 |  |
| 2026-12-15 14:03:20 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-15 14:02:53 | Giriulla (Maha Oya) | 2.53 | 🟢 Normal | -0.099 |  |
| 2026-12-15 14:02:42 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.18 | 🟢 Normal | 0.000 |  |
| 2026-12-15 14:02:17 | Ellagawa (Kalu Ganga) | 7.08 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-15 14:02:14 | Siyambalanduwa (Heda Oya) | 1.08 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 14:02:09 | Thanamalwila (Kirindi Oya) | 1.47 | 🟢 Normal | -0.142 |  |
| 2026-12-15 14:02:05 | Moraketiya (Walawe Ganga) | 3.07 | 🟡 Alert | 0.000 |  |
| 2026-12-15 14:01:51 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 14:01:33 | Deraniyagala (Kelani Ganga) | 0.82 | 🟢 Normal | -0.051 |  |
| 2026-12-15 14:01:32 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-15 14:01:22 | Moragaswewa (Deduru Oya) | 3.80 | 🟢 Normal | -0.081 |  |
| 2026-12-15 14:00:46 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 14:00:45 | Nakkala (Kumbukkan Oya) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-15 14:00:40 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-15 14:00:38 | Wellawaya (Kirindi Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-15 14:00:37 | Weraganthota (Mahaweli Ganga) | -0.14 | 🟢 Normal | -0.159 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 14:22:59 | Moraketiya (Walawe Ganga) | 3.07 | 🟡 Alert | 0.000 |  |
| 2026-12-15 14:05:14 | Manampitiya (Mahaweli Ganga) | 3.30 | 🟡 Alert | -0.030 |  |
| 2026-12-15 14:06:36 | Panadugama (Nilwala Ganga) | 5.10 | 🟡 Alert | -0.114 |  |
| 2026-12-15 14:03:56 | Kithulgala (Kelani Ganga) | 1.73 | 🟢 Normal | 0.277 | 🔺 Rising |
| 2026-12-15 14:00:40 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-15 14:06:08 | Putupaula (Kalu Ganga) | 0.88 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-15 14:02:17 | Ellagawa (Kalu Ganga) | 7.08 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-15 14:02:14 | Siyambalanduwa (Heda Oya) | 1.08 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-15 14:00:38 | Wellawaya (Kirindi Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-15 14:01:51 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 14:09:03 | Horowpothana (Yan Oya) | 2.46 | 🟢 Normal | 0.000 |  |
| 2026-12-15 12:03:22 | Galgamuwa (Mee Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-15 14:03:37 | Baddegama (Gin Ganga) | 2.28 | 🟢 Normal | 0.000 |  |
| 2026-12-15 14:01:32 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-15 14:04:03 | Thaldena (Mahaweli Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-15 14:03:54 | Thanthirimale (Malwathu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-12-15 14:08:33 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-15 14:02:42 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.18 | 🟢 Normal | 0.000 |  |
| 2026-12-15 14:16:12 | Magura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.009 |  |
| 2026-12-15 14:03:20 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | -0.010 |  |
| 2026-12-15 14:10:30 | Thalgahagoda (Nilwala Ganga) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-15 14:04:46 | Norwood (Kelani Ganga) | 0.86 | 🟢 Normal | -0.010 |  |
| 2026-12-15 14:06:57 | Katharagama (Menik Ganga) | 0.02 | 🟢 Normal | -0.010 |  |
| 2026-12-15 14:00:45 | Nakkala (Kumbukkan Oya) | 1.45 | 🟢 Normal | -0.010 |  |
| 2026-12-15 14:07:59 | Holombuwa (Kelani Ganga) | 0.98 | 🟢 Normal | -0.019 |  |
| 2026-12-15 14:06:19 | Peradeniya (Mahaweli Ganga) | 3.30 | 🟢 Normal | -0.020 |  |
| 2026-12-15 14:03:28 | Thawalama (Gin Ganga) | 2.03 | 🟢 Normal | -0.033 |  |
| 2026-12-15 14:06:04 | Urawa (Nilwala Ganga) | 1.28 | 🟢 Normal | -0.034 |  |
| 2026-12-15 14:06:40 | Dunamale (Aththanagalu Oya) | 1.88 | 🟢 Normal | -0.041 |  |
| 2026-12-15 14:01:33 | Deraniyagala (Kelani Ganga) | 0.82 | 🟢 Normal | -0.051 |  |
| 2026-12-15 14:01:22 | Moragaswewa (Deduru Oya) | 3.80 | 🟢 Normal | -0.081 |  |
| 2026-12-15 14:02:53 | Giriulla (Maha Oya) | 2.53 | 🟢 Normal | -0.099 |  |
| 2026-12-15 14:06:01 | Badalgama (Maha Oya) | 3.91 | 🟢 Normal | -0.119 |  |
| 2026-12-15 14:03:24 | Hanwella (Kelani Ganga) | 3.62 | 🟢 Normal | -0.119 |  |
| 2026-12-15 14:08:15 | Glencourse (Kelani Ganga) | 11.10 | 🟢 Normal | -0.131 |  |
| 2026-12-15 14:02:09 | Thanamalwila (Kirindi Oya) | 1.47 | 🟢 Normal | -0.142 |  |
| 2026-12-15 14:00:37 | Weraganthota (Mahaweli Ganga) | -0.14 | 🟢 Normal | -0.159 |  |
| 2026-12-15 14:06:45 | Rathnapura (Kalu Ganga) | 3.30 | 🟢 Normal | -0.189 |  |
| 2026-12-15 14:11:35 | Pitabeddara (Nilwala Ganga) | 1.71 | 🟢 Normal | -0.227 |  |

## River Water Level Charts by Station

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)