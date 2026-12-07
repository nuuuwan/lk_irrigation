# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_16:22:18-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **336,182 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Thalgahagoda — Minor Flood; 🟡 Horowpothana — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 16:22:18 | Urawa (Nilwala Ganga) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-07 16:17:02 | Horowpothana (Yan Oya) | 6.25 | 🟡 Alert | 0.068 | 🔺 Rising |
| 2026-12-07 16:17:00 | Manampitiya (Mahaweli Ganga) | 5.08 | 🟠 Minor Flood | 0.044 | 🔺 Rising |
| 2026-12-07 16:09:57 | Panadugama (Nilwala Ganga) | 5.78 | 🟡 Alert | -0.024 |  |
| 2026-12-07 16:09:05 | Moragaswewa (Deduru Oya) | 3.72 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-07 16:08:27 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-07 16:07:14 | Badalgama (Maha Oya) | 3.45 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-07 16:06:48 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 16:06:16 | Rathnapura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.021 |  |
| 2026-12-07 16:06:14 | Galgamuwa (Mee Oya) | 1.63 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-07 16:05:48 | Holombuwa (Kelani Ganga) | 2.91 | 🟢 Normal | -0.030 |  |
| 2026-12-07 16:05:38 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-07 16:05:15 | Baddegama (Gin Ganga) | 2.61 | 🟢 Normal | -0.019 |  |
| 2026-12-07 16:05:14 | Katharagama (Menik Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-07 16:04:20 | Magura (Kalu Ganga) | 1.97 | 🟢 Normal | -0.021 |  |
| 2026-12-07 16:04:19 | Thawalama (Gin Ganga) | 2.15 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-07 16:04:02 | Deraniyagala (Kelani Ganga) | 0.95 | 🟢 Normal | -0.029 |  |
| 2026-12-07 16:03:42 | Ellagawa (Kalu Ganga) | 5.78 | 🟢 Normal | -0.020 |  |
| 2026-12-07 16:03:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.24 | 🟢 Normal | -0.030 |  |
| 2026-12-07 16:03:13 | Peradeniya (Mahaweli Ganga) | 4.50 | 🟢 Normal | -0.048 |  |
| 2026-12-07 16:03:00 | Hanwella (Kelani Ganga) | 2.33 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-07 16:02:46 | Nakkala (Kumbukkan Oya) | 2.09 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-07 16:02:26 | Kithulgala (Kelani Ganga) | 2.05 | 🟢 Normal | -0.020 |  |
| 2026-12-07 16:02:13 | Putupaula (Kalu Ganga) | 0.92 | 🟢 Normal | -0.053 |  |
| 2026-12-07 16:02:12 | Thaldena (Mahaweli Ganga) | 1.50 | 🟢 Normal | -0.050 |  |
| 2026-12-07 16:02:07 | Glencourse (Kelani Ganga) | 11.14 | 🟢 Normal | 0.181 | 🔺 Rising |
| 2026-12-07 16:02:05 | Giriulla (Maha Oya) | 3.62 | 🟢 Normal | 0.465 | 🔺 Rising |
| 2026-12-07 16:02:05 | Norwood (Kelani Ganga) | 0.99 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-07 16:01:43 | Siyambalanduwa (Heda Oya) | 2.42 | 🟢 Normal | -0.078 |  |
| 2026-12-07 16:01:41 | Thanthirimale (Malwathu Oya) | 1.86 | 🟢 Normal | -0.030 |  |
| 2026-12-07 16:01:39 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-07 16:01:30 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.031 |  |
| 2026-12-07 16:01:14 | Yaka Wewa (Ma Oya) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-07 16:01:10 | Nawalapitiya (Mahaweli Ganga) | 1.60 | 🟢 Normal | -0.031 |  |
| 2026-12-07 16:00:50 | Padiyathalawa (Maduru Oya) | 2.18 | 🟢 Normal | 0.211 | 🔺 Rising |
| 2026-12-07 16:00:40 | Pitabeddara (Nilwala Ganga) | 1.61 | 🟢 Normal | -0.040 |  |
| 2026-12-07 16:00:33 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-07 16:00:13 | Weraganthota (Mahaweli Ganga) | 3.31 | 🟢 Normal | 0.410 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 16:17:00 | Manampitiya (Mahaweli Ganga) | 5.08 | 🟠 Minor Flood | 0.044 | 🔺 Rising |
| 2026-12-07 16:06:48 | Thalgahagoda (Nilwala Ganga) | 1.70 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 16:17:02 | Horowpothana (Yan Oya) | 6.25 | 🟡 Alert | 0.068 | 🔺 Rising |
| 2026-12-07 16:09:57 | Panadugama (Nilwala Ganga) | 5.78 | 🟡 Alert | -0.024 |  |
| 2026-12-07 16:02:05 | Giriulla (Maha Oya) | 3.62 | 🟢 Normal | 0.465 | 🔺 Rising |
| 2026-12-07 16:00:13 | Weraganthota (Mahaweli Ganga) | 3.31 | 🟢 Normal | 0.410 | 🔺 Rising |
| 2026-12-07 16:00:50 | Padiyathalawa (Maduru Oya) | 2.18 | 🟢 Normal | 0.211 | 🔺 Rising |
| 2026-12-07 16:02:07 | Glencourse (Kelani Ganga) | 11.14 | 🟢 Normal | 0.181 | 🔺 Rising |
| 2026-12-07 16:03:00 | Hanwella (Kelani Ganga) | 2.33 | 🟢 Normal | 0.101 | 🔺 Rising |
| 2026-12-07 16:06:14 | Galgamuwa (Mee Oya) | 1.63 | 🟢 Normal | 0.079 | 🔺 Rising |
| 2026-12-07 16:04:19 | Thawalama (Gin Ganga) | 2.15 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-07 16:07:14 | Badalgama (Maha Oya) | 3.45 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-07 16:02:05 | Norwood (Kelani Ganga) | 0.99 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-07 16:02:46 | Nakkala (Kumbukkan Oya) | 2.09 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-07 16:09:05 | Moragaswewa (Deduru Oya) | 3.72 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-07 15:01:12 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-07 16:00:33 | Thanamalwila (Kirindi Oya) | 1.42 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-07 16:08:27 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-07 16:01:14 | Yaka Wewa (Ma Oya) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-07 16:05:38 | Moraketiya (Walawe Ganga) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-07 16:05:14 | Katharagama (Menik Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-07 16:22:18 | Urawa (Nilwala Ganga) | 1.04 | 🟢 Normal | -0.010 |  |
| 2026-12-07 16:01:39 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-07 16:05:15 | Baddegama (Gin Ganga) | 2.61 | 🟢 Normal | -0.019 |  |
| 2026-12-07 16:03:42 | Ellagawa (Kalu Ganga) | 5.78 | 🟢 Normal | -0.020 |  |
| 2026-12-07 16:02:26 | Kithulgala (Kelani Ganga) | 2.05 | 🟢 Normal | -0.020 |  |
| 2026-12-07 16:06:16 | Rathnapura (Kalu Ganga) | 1.85 | 🟢 Normal | -0.021 |  |
| 2026-12-07 16:04:20 | Magura (Kalu Ganga) | 1.97 | 🟢 Normal | -0.021 |  |
| 2026-12-07 16:04:02 | Deraniyagala (Kelani Ganga) | 0.95 | 🟢 Normal | -0.029 |  |
| 2026-12-07 16:01:41 | Thanthirimale (Malwathu Oya) | 1.86 | 🟢 Normal | -0.030 |  |
| 2026-12-07 16:03:41 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.24 | 🟢 Normal | -0.030 |  |
| 2026-12-07 16:05:48 | Holombuwa (Kelani Ganga) | 2.91 | 🟢 Normal | -0.030 |  |
| 2026-12-07 16:01:30 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.031 |  |
| 2026-12-07 16:01:10 | Nawalapitiya (Mahaweli Ganga) | 1.60 | 🟢 Normal | -0.031 |  |
| 2026-12-07 16:00:40 | Pitabeddara (Nilwala Ganga) | 1.61 | 🟢 Normal | -0.040 |  |
| 2026-12-07 16:03:13 | Peradeniya (Mahaweli Ganga) | 4.50 | 🟢 Normal | -0.048 |  |
| 2026-12-07 16:02:12 | Thaldena (Mahaweli Ganga) | 1.50 | 🟢 Normal | -0.050 |  |
| 2026-12-07 16:02:13 | Putupaula (Kalu Ganga) | 0.92 | 🟢 Normal | -0.053 |  |
| 2026-12-07 16:01:43 | Siyambalanduwa (Heda Oya) | 2.42 | 🟢 Normal | -0.078 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)