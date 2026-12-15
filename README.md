# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--15_08:17:32-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **343,026 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Panadugama — Alert; 🟡 Manampitiya — Alert; 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 08:17:32 | Magura (Kalu Ganga) | 1.78 | 🟢 Normal | -0.016 |  |
| 2026-12-15 08:14:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.13 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-15 08:12:51 | Urawa (Nilwala Ganga) | 1.65 | 🟢 Normal | -0.443 |  |
| 2026-12-15 08:11:45 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | -0.009 |  |
| 2026-12-15 08:11:35 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-15 08:11:04 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | -0.009 |  |
| 2026-12-15 08:10:04 | Pitabeddara (Nilwala Ganga) | 3.28 | 🟢 Normal | -0.223 |  |
| 2026-12-15 08:08:55 | Moragaswewa (Deduru Oya) | 3.95 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-15 08:08:54 | Rathnapura (Kalu Ganga) | 4.29 | 🟢 Normal | -0.011 |  |
| 2026-12-15 08:07:16 | Thanthirimale (Malwathu Oya) | 2.45 | 🟢 Normal | -0.010 |  |
| 2026-12-15 08:06:55 | Galgamuwa (Mee Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-15 08:06:31 | Panadugama (Nilwala Ganga) | 5.50 | 🟡 Alert | 0.087 | 🔺 Rising |
| 2026-12-15 08:06:05 | Holombuwa (Kelani Ganga) | 1.15 | 🟢 Normal | -0.032 |  |
| 2026-12-15 08:05:50 | Putupaula (Kalu Ganga) | 0.91 | 🟢 Normal | -0.021 |  |
| 2026-12-15 08:05:27 | Kuda Oya (Kirindi Oya) | 1.76 | 🟢 Normal | -0.057 |  |
| 2026-12-15 08:05:05 | Siyambalanduwa (Heda Oya) | 1.08 | 🟢 Normal | -0.012 |  |
| 2026-12-15 08:04:52 | Dunamale (Aththanagalu Oya) | 2.18 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-15 08:04:37 | Nagalagam Street (Kelani Ganga) | 0.56 | 🟢 Normal | -0.120 |  |
| 2026-12-15 08:04:35 | Katharagama (Menik Ganga) | 0.09 | 🟢 Normal | -0.019 |  |
| 2026-12-15 08:04:32 | Glencourse (Kelani Ganga) | 12.38 | 🟢 Normal | -0.231 |  |
| 2026-12-15 08:04:21 | Manampitiya (Mahaweli Ganga) | 3.20 | 🟡 Alert | 0.031 | 🔺 Rising |
| 2026-12-15 08:04:07 | Peradeniya (Mahaweli Ganga) | 3.50 | 🟢 Normal | 0.000 |  |
| 2026-12-15 08:04:06 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-15 08:03:42 | Hanwella (Kelani Ganga) | 4.00 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-15 08:03:36 | Moraketiya (Walawe Ganga) | 3.12 | 🟡 Alert | -0.047 |  |
| 2026-12-15 08:03:21 | Deraniyagala (Kelani Ganga) | 1.05 | 🟢 Normal | -0.177 |  |
| 2026-12-15 08:02:46 | Badalgama (Maha Oya) | 4.42 | 🟢 Normal | 0.133 | 🔺 Rising |
| 2026-12-15 08:02:21 | Thaldena (Mahaweli Ganga) | 0.94 | 🟢 Normal | -0.020 |  |
| 2026-12-15 08:02:07 | Ellagawa (Kalu Ganga) | 6.65 | 🟢 Normal | 0.107 | 🔺 Rising |
| 2026-12-15 08:02:03 | Thalgahagoda (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-15 08:01:58 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 08:01:56 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | -0.020 |  |
| 2026-12-15 08:01:48 | Kithulgala (Kelani Ganga) | 1.79 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-15 08:01:38 | Baddegama (Gin Ganga) | 2.25 | 🟢 Normal | -0.013 |  |
| 2026-12-15 08:01:27 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | -0.020 |  |
| 2026-12-15 08:01:22 | Thanamalwila (Kirindi Oya) | 1.89 | 🟢 Normal | -0.061 |  |
| 2026-12-15 08:01:06 | Giriulla (Maha Oya) | 3.49 | 🟢 Normal | -0.291 |  |
| 2026-12-15 08:00:47 | Weraganthota (Mahaweli Ganga) | -0.54 | 🟢 Normal | -0.081 |  |
| 2026-12-15 08:00:21 | Nakkala (Kumbukkan Oya) | 1.56 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-15 08:06:31 | Panadugama (Nilwala Ganga) | 5.50 | 🟡 Alert | 0.087 | 🔺 Rising |
| 2026-12-15 08:04:21 | Manampitiya (Mahaweli Ganga) | 3.20 | 🟡 Alert | 0.031 | 🔺 Rising |
| 2026-12-15 08:03:36 | Moraketiya (Walawe Ganga) | 3.12 | 🟡 Alert | -0.047 |  |
| 2026-12-15 08:02:46 | Badalgama (Maha Oya) | 4.42 | 🟢 Normal | 0.133 | 🔺 Rising |
| 2026-12-15 08:02:07 | Ellagawa (Kalu Ganga) | 6.65 | 🟢 Normal | 0.107 | 🔺 Rising |
| 2026-12-15 08:03:42 | Hanwella (Kelani Ganga) | 4.00 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-15 08:02:03 | Thalgahagoda (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-15 08:04:52 | Dunamale (Aththanagalu Oya) | 2.18 | 🟢 Normal | 0.043 | 🔺 Rising |
| 2026-12-15 08:01:48 | Kithulgala (Kelani Ganga) | 1.79 | 🟢 Normal | 0.035 | 🔺 Rising |
| 2026-12-15 08:14:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.13 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-15 08:08:55 | Moragaswewa (Deduru Oya) | 3.95 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-15 08:11:35 | Thawalama (Gin Ganga) | 2.10 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-15 08:01:58 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-15 08:06:55 | Galgamuwa (Mee Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-15 08:04:06 | Norwood (Kelani Ganga) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-15 08:04:07 | Peradeniya (Mahaweli Ganga) | 3.50 | 🟢 Normal | 0.000 |  |
| 2026-12-15 08:11:04 | Horowpothana (Yan Oya) | 2.48 | 🟢 Normal | -0.009 |  |
| 2026-12-15 08:11:45 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | -0.009 |  |
| 2026-12-15 08:07:16 | Thanthirimale (Malwathu Oya) | 2.45 | 🟢 Normal | -0.010 |  |
| 2026-12-15 08:00:21 | Nakkala (Kumbukkan Oya) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-15 08:08:54 | Rathnapura (Kalu Ganga) | 4.29 | 🟢 Normal | -0.011 |  |
| 2026-12-15 08:05:05 | Siyambalanduwa (Heda Oya) | 1.08 | 🟢 Normal | -0.012 |  |
| 2026-12-15 08:01:38 | Baddegama (Gin Ganga) | 2.25 | 🟢 Normal | -0.013 |  |
| 2026-12-15 08:17:32 | Magura (Kalu Ganga) | 1.78 | 🟢 Normal | -0.016 |  |
| 2026-12-15 08:04:35 | Katharagama (Menik Ganga) | 0.09 | 🟢 Normal | -0.019 |  |
| 2026-12-15 08:01:27 | Wellawaya (Kirindi Oya) | 1.30 | 🟢 Normal | -0.020 |  |
| 2026-12-15 08:01:56 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | -0.020 |  |
| 2026-12-15 08:02:21 | Thaldena (Mahaweli Ganga) | 0.94 | 🟢 Normal | -0.020 |  |
| 2026-12-15 08:05:50 | Putupaula (Kalu Ganga) | 0.91 | 🟢 Normal | -0.021 |  |
| 2026-12-15 08:06:05 | Holombuwa (Kelani Ganga) | 1.15 | 🟢 Normal | -0.032 |  |
| 2026-12-15 08:05:27 | Kuda Oya (Kirindi Oya) | 1.76 | 🟢 Normal | -0.057 |  |
| 2026-12-15 08:01:22 | Thanamalwila (Kirindi Oya) | 1.89 | 🟢 Normal | -0.061 |  |
| 2026-12-15 08:00:47 | Weraganthota (Mahaweli Ganga) | -0.54 | 🟢 Normal | -0.081 |  |
| 2026-12-15 08:04:37 | Nagalagam Street (Kelani Ganga) | 0.56 | 🟢 Normal | -0.120 |  |
| 2026-12-15 08:03:21 | Deraniyagala (Kelani Ganga) | 1.05 | 🟢 Normal | -0.177 |  |
| 2026-12-15 08:10:04 | Pitabeddara (Nilwala Ganga) | 3.28 | 🟢 Normal | -0.223 |  |
| 2026-12-15 08:04:32 | Glencourse (Kelani Ganga) | 12.38 | 🟢 Normal | -0.231 |  |
| 2026-12-15 08:01:06 | Giriulla (Maha Oya) | 3.49 | 🟢 Normal | -0.291 |  |
| 2026-12-15 08:12:51 | Urawa (Nilwala Ganga) | 1.65 | 🟢 Normal | -0.443 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)