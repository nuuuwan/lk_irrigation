# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--12_08:25:33-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **340,320 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 08:25:33 | Urawa (Nilwala Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:15:10 | Horowpothana (Yan Oya) | 2.36 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-12 08:10:33 | Moraketiya (Walawe Ganga) | 1.05 | 🟢 Normal | -0.019 |  |
| 2026-12-12 08:10:23 | Magura (Kalu Ganga) | 1.54 | 🟢 Normal | -0.020 |  |
| 2026-12-12 08:09:00 | Rathnapura (Kalu Ganga) | 1.34 | 🟢 Normal | -0.018 |  |
| 2026-12-12 08:08:57 | Putupaula (Kalu Ganga) | 0.63 | 🟢 Normal | -0.106 |  |
| 2026-12-12 08:08:11 | Holombuwa (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:07:30 | Dunamale (Aththanagalu Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:05:05 | Thaldena (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-12 08:05:01 | Ellagawa (Kalu Ganga) | 4.87 | 🟢 Normal | -0.019 |  |
| 2026-12-12 08:04:58 | Peradeniya (Mahaweli Ganga) | 3.45 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-12 08:04:54 | Glencourse (Kelani Ganga) | 9.84 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 08:04:44 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | -0.720 |  |
| 2026-12-12 08:04:14 | Nakkala (Kumbukkan Oya) | 1.55 | 🟢 Normal | -0.019 |  |
| 2026-12-12 08:04:06 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | -0.010 |  |
| 2026-12-12 08:04:05 | Giriulla (Maha Oya) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:04:04 | Katharagama (Menik Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:04:04 | Moragaswewa (Deduru Oya) | 1.60 | 🟢 Normal | -0.010 |  |
| 2026-12-12 08:03:59 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:03:56 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | -0.039 |  |
| 2026-12-12 08:03:54 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | -0.720 |  |
| 2026-12-12 08:03:49 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 08:03:45 | Manampitiya (Mahaweli Ganga) | 3.21 | 🟡 Alert | 0.000 |  |
| 2026-12-12 08:03:43 | Siyambalanduwa (Heda Oya) | 1.29 | 🟢 Normal | 0.227 | 🔺 Rising |
| 2026-12-12 08:03:40 | Weraganthota (Mahaweli Ganga) | -0.17 | 🟢 Normal | -0.075 |  |
| 2026-12-12 08:03:30 | Hanwella (Kelani Ganga) | 1.60 | 🟢 Normal | -0.020 |  |
| 2026-12-12 08:03:21 | Panadugama (Nilwala Ganga) | 3.34 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:03:00 | Thanthirimale (Malwathu Oya) | 6.65 | 🟡 Alert | -0.029 |  |
| 2026-12-12 08:02:53 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:02:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.22 | 🟢 Normal | -0.120 |  |
| 2026-12-12 08:02:26 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | -0.255 |  |
| 2026-12-12 08:02:20 | Deraniyagala (Kelani Ganga) | 0.54 | 🟢 Normal | -0.030 |  |
| 2026-12-12 08:01:59 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | -0.021 |  |
| 2026-12-12 08:01:42 | Pitabeddara (Nilwala Ganga) | 1.06 | 🟢 Normal | -0.017 |  |
| 2026-12-12 08:01:41 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:01:38 | Badalgama (Maha Oya) | 3.01 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:01:30 | Baddegama (Gin Ganga) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:01:14 | Wellawaya (Kirindi Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:01:00 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.131 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 08:03:45 | Manampitiya (Mahaweli Ganga) | 3.21 | 🟡 Alert | 0.000 |  |
| 2026-12-12 08:03:00 | Thanthirimale (Malwathu Oya) | 6.65 | 🟡 Alert | -0.029 |  |
| 2026-12-12 08:03:43 | Siyambalanduwa (Heda Oya) | 1.29 | 🟢 Normal | 0.227 | 🔺 Rising |
| 2026-12-12 08:04:58 | Peradeniya (Mahaweli Ganga) | 3.45 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-12 06:15:20 | Thalgahagoda (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-12 08:15:10 | Horowpothana (Yan Oya) | 2.36 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-12 08:04:54 | Glencourse (Kelani Ganga) | 9.84 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-12 08:05:05 | Thaldena (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-12 08:03:49 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-12 08:01:14 | Wellawaya (Kirindi Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:01:41 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:04:05 | Giriulla (Maha Oya) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:02:53 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:01:30 | Baddegama (Gin Ganga) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:03:21 | Panadugama (Nilwala Ganga) | 3.34 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:03:59 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:07:30 | Dunamale (Aththanagalu Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:04:04 | Katharagama (Menik Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:01:38 | Badalgama (Maha Oya) | 3.01 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:08:11 | Holombuwa (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:25:33 | Urawa (Nilwala Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-12 08:04:04 | Moragaswewa (Deduru Oya) | 1.60 | 🟢 Normal | -0.010 |  |
| 2026-12-12 08:04:06 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | -0.010 |  |
| 2026-12-12 08:01:42 | Pitabeddara (Nilwala Ganga) | 1.06 | 🟢 Normal | -0.017 |  |
| 2026-12-12 08:09:00 | Rathnapura (Kalu Ganga) | 1.34 | 🟢 Normal | -0.018 |  |
| 2026-12-12 08:10:33 | Moraketiya (Walawe Ganga) | 1.05 | 🟢 Normal | -0.019 |  |
| 2026-12-12 08:05:01 | Ellagawa (Kalu Ganga) | 4.87 | 🟢 Normal | -0.019 |  |
| 2026-12-12 08:04:14 | Nakkala (Kumbukkan Oya) | 1.55 | 🟢 Normal | -0.019 |  |
| 2026-12-12 08:03:30 | Hanwella (Kelani Ganga) | 1.60 | 🟢 Normal | -0.020 |  |
| 2026-12-12 08:10:23 | Magura (Kalu Ganga) | 1.54 | 🟢 Normal | -0.020 |  |
| 2026-12-12 08:01:59 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | -0.021 |  |
| 2026-12-12 08:02:20 | Deraniyagala (Kelani Ganga) | 0.54 | 🟢 Normal | -0.030 |  |
| 2026-12-12 08:03:56 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | -0.039 |  |
| 2026-12-12 08:03:40 | Weraganthota (Mahaweli Ganga) | -0.17 | 🟢 Normal | -0.075 |  |
| 2026-12-12 08:08:57 | Putupaula (Kalu Ganga) | 0.63 | 🟢 Normal | -0.106 |  |
| 2026-12-12 08:02:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.22 | 🟢 Normal | -0.120 |  |
| 2026-12-12 08:01:00 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.131 |  |
| 2026-12-12 08:02:26 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | -0.255 |  |
| 2026-12-12 08:04:44 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | -0.720 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)