# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--31_06:09:38-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **357,273 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 06:09:38 | Magura (Kalu Ganga) | 2.21 | 🟢 Normal | -0.122 |  |
| 2026-12-31 06:08:48 | Peradeniya (Mahaweli Ganga) | 1.96 | 🟢 Normal | -0.036 |  |
| 2026-12-31 06:08:41 | Panadugama (Nilwala Ganga) | 3.34 | 🟢 Normal | -0.027 |  |
| 2026-12-31 06:08:34 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.38 | 🟢 Normal | 0.126 | 🔺 Rising |
| 2026-12-31 06:07:58 | Yaka Wewa (Ma Oya) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-31 06:07:36 | Horowpothana (Yan Oya) | 3.12 | 🟢 Normal | -0.018 |  |
| 2026-12-31 06:06:38 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | -0.028 |  |
| 2026-12-31 06:06:05 | Thalgahagoda (Nilwala Ganga) | 0.41 | 🟢 Normal | -0.018 |  |
| 2026-12-31 06:06:03 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | -0.088 |  |
| 2026-12-31 06:05:42 | Padiyathalawa (Maduru Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-31 06:05:31 | Manampitiya (Mahaweli Ganga) | 3.34 | 🟡 Alert | 0.000 |  |
| 2026-12-31 06:05:24 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.116 | 🔺 Rising |
| 2026-12-31 06:05:23 | Putupaula (Kalu Ganga) | 0.86 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-31 06:04:38 | Holombuwa (Kelani Ganga) | 0.47 | 🟢 Normal | 0.000 |  |
| 2026-12-31 06:04:33 | Siyambalanduwa (Heda Oya) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-31 06:04:27 | Urawa (Nilwala Ganga) | 0.59 | 🟢 Normal | -0.010 |  |
| 2026-12-31 06:03:58 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-31 06:03:50 | Baddegama (Gin Ganga) | 2.25 | 🟢 Normal | 0.000 |  |
| 2026-12-31 06:03:41 | Kithulgala (Kelani Ganga) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-12-31 06:03:06 | Wellawaya (Kirindi Oya) | 1.41 | 🟢 Normal | -0.051 |  |
| 2026-12-31 06:03:02 | Glencourse (Kelani Ganga) | 9.40 | 🟢 Normal | -0.020 |  |
| 2026-12-31 06:03:02 | Ellagawa (Kalu Ganga) | 5.63 | 🟢 Normal | -0.019 |  |
| 2026-12-31 06:02:42 | Nakkala (Kumbukkan Oya) | 1.66 | 🟢 Normal | -0.013 |  |
| 2026-12-31 06:02:33 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | -0.013 |  |
| 2026-12-31 06:02:33 | Rathnapura (Kalu Ganga) | 2.02 | 🟢 Normal | -0.100 |  |
| 2026-12-31 06:02:30 | Manampitiya (Mahaweli Ganga) | 3.34 | 🟡 Alert | 0.000 |  |
| 2026-12-31 06:02:23 | Thawalama (Gin Ganga) | 1.93 | 🟢 Normal | -0.021 |  |
| 2026-12-31 06:02:22 | Dunamale (Aththanagalu Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-31 06:02:20 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | -0.021 |  |
| 2026-12-31 06:02:09 | Hanwella (Kelani Ganga) | 1.15 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-31 06:02:05 | Moragaswewa (Deduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-31 06:01:58 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | -0.010 |  |
| 2026-12-31 06:01:33 | Giriulla (Maha Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-31 06:01:29 | Thanamalwila (Kirindi Oya) | 1.63 | 🟢 Normal | -0.020 |  |
| 2026-12-31 06:01:25 | Moraketiya (Walawe Ganga) | 2.79 | 🟢 Normal | -0.182 |  |
| 2026-12-31 06:01:25 | Thaldena (Mahaweli Ganga) | 1.06 | 🟢 Normal | -0.011 |  |
| 2026-12-31 06:01:18 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | -0.020 |  |
| 2026-12-31 05:31:58 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | -0.088 |  |
| 2026-12-31 05:31:31 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | -0.088 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 06:05:31 | Manampitiya (Mahaweli Ganga) | 3.34 | 🟡 Alert | 0.000 |  |
| 2026-12-31 06:08:34 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.38 | 🟢 Normal | 0.126 | 🔺 Rising |
| 2026-12-31 06:05:24 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.116 | 🔺 Rising |
| 2026-12-30 18:04:20 | Weraganthota (Mahaweli Ganga) | 0.59 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-31 06:05:23 | Putupaula (Kalu Ganga) | 0.86 | 🟢 Normal | 0.072 | 🔺 Rising |
| 2026-12-31 06:02:09 | Hanwella (Kelani Ganga) | 1.15 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-31 06:02:05 | Moragaswewa (Deduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-31 06:07:58 | Yaka Wewa (Ma Oya) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-31 06:01:33 | Giriulla (Maha Oya) | 1.17 | 🟢 Normal | 0.000 |  |
| 2026-12-31 06:03:58 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-31 06:03:50 | Baddegama (Gin Ganga) | 2.25 | 🟢 Normal | 0.000 |  |
| 2026-12-31 06:05:42 | Padiyathalawa (Maduru Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-31 06:04:33 | Siyambalanduwa (Heda Oya) | 1.67 | 🟢 Normal | 0.000 |  |
| 2026-12-31 06:02:22 | Dunamale (Aththanagalu Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-31 06:04:38 | Holombuwa (Kelani Ganga) | 0.47 | 🟢 Normal | 0.000 |  |
| 2026-12-31 06:03:41 | Kithulgala (Kelani Ganga) | 1.59 | 🟢 Normal | -0.010 |  |
| 2026-12-31 06:04:27 | Urawa (Nilwala Ganga) | 0.59 | 🟢 Normal | -0.010 |  |
| 2026-12-31 06:01:58 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | -0.010 |  |
| 2026-12-31 06:01:25 | Thaldena (Mahaweli Ganga) | 1.06 | 🟢 Normal | -0.011 |  |
| 2026-12-31 06:02:42 | Nakkala (Kumbukkan Oya) | 1.66 | 🟢 Normal | -0.013 |  |
| 2026-12-31 06:02:33 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | -0.013 |  |
| 2026-12-31 06:06:05 | Thalgahagoda (Nilwala Ganga) | 0.41 | 🟢 Normal | -0.018 |  |
| 2026-12-31 06:07:36 | Horowpothana (Yan Oya) | 3.12 | 🟢 Normal | -0.018 |  |
| 2026-12-31 06:03:02 | Ellagawa (Kalu Ganga) | 5.63 | 🟢 Normal | -0.019 |  |
| 2026-12-31 06:03:02 | Glencourse (Kelani Ganga) | 9.40 | 🟢 Normal | -0.020 |  |
| 2026-12-31 06:01:29 | Thanamalwila (Kirindi Oya) | 1.63 | 🟢 Normal | -0.020 |  |
| 2026-12-31 06:01:18 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | -0.020 |  |
| 2026-12-31 06:02:20 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | -0.021 |  |
| 2026-12-31 06:02:23 | Thawalama (Gin Ganga) | 1.93 | 🟢 Normal | -0.021 |  |
| 2026-12-30 18:01:10 | Thanthirimale (Malwathu Oya) | 1.47 | 🟢 Normal | -0.021 |  |
| 2026-12-31 06:08:41 | Panadugama (Nilwala Ganga) | 3.34 | 🟢 Normal | -0.027 |  |
| 2026-12-31 06:06:38 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | -0.028 |  |
| 2026-12-31 06:08:48 | Peradeniya (Mahaweli Ganga) | 1.96 | 🟢 Normal | -0.036 |  |
| 2026-12-31 06:03:06 | Wellawaya (Kirindi Oya) | 1.41 | 🟢 Normal | -0.051 |  |
| 2026-12-30 17:05:29 | Galgamuwa (Mee Oya) | 0.56 | 🟢 Normal | -0.060 |  |
| 2026-12-31 06:06:03 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | -0.088 |  |
| 2026-12-31 06:02:33 | Rathnapura (Kalu Ganga) | 2.02 | 🟢 Normal | -0.100 |  |
| 2026-12-31 06:09:38 | Magura (Kalu Ganga) | 2.21 | 🟢 Normal | -0.122 |  |
| 2026-12-31 06:01:25 | Moraketiya (Walawe Ganga) | 2.79 | 🟢 Normal | -0.182 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)