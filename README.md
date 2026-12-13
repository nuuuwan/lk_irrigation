# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_06:21:22-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,152 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟡 Thanthirimale — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **42** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 06:21:22 | Thalgahagoda (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:13:14 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:10:02 | Panadugama (Nilwala Ganga) | 3.46 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-13 06:09:50 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | -0.028 |  |
| 2026-12-13 06:09:46 | Thalgahagoda (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:09:34 | Peradeniya (Mahaweli Ganga) | 3.62 | 🟢 Normal | -0.053 |  |
| 2026-12-13 06:09:29 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | -0.010 |  |
| 2026-12-13 06:09:16 | Padiyathalawa (Maduru Oya) | 1.70 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-13 06:08:37 | Katharagama (Menik Ganga) | 0.06 | 🟢 Normal | -0.027 |  |
| 2026-12-13 06:08:35 | Ellagawa (Kalu Ganga) | 5.90 | 🟢 Normal | -0.036 |  |
| 2026-12-13 06:08:03 | Horowpothana (Yan Oya) | 2.29 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:07:42 | Weraganthota (Mahaweli Ganga) | 0.81 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-13 06:06:28 | Nagalagam Street (Kelani Ganga) | 0.73 | 🟢 Normal | -0.066 |  |
| 2026-12-13 06:06:25 | Horowpothana (Yan Oya) | 2.29 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:05:57 | Hanwella (Kelani Ganga) | 2.72 | 🟢 Normal | -0.031 |  |
| 2026-12-13 06:05:41 | Nakkala (Kumbukkan Oya) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:05:40 | Badalgama (Maha Oya) | 2.93 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 06:05:21 | Thaldena (Mahaweli Ganga) | 1.18 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-13 06:05:04 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:05:00 | Deraniyagala (Kelani Ganga) | 0.64 | 🟢 Normal | -0.019 |  |
| 2026-12-13 06:04:21 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | -0.042 |  |
| 2026-12-13 06:04:15 | Rathnapura (Kalu Ganga) | 2.02 | 🟢 Normal | -0.105 |  |
| 2026-12-13 06:04:08 | Norwood (Kelani Ganga) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-13 06:03:56 | Siyambalanduwa (Heda Oya) | 1.57 | 🟢 Normal | -0.078 |  |
| 2026-12-13 06:03:52 | Pitabeddara (Nilwala Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:03:38 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:03:38 | Baddegama (Gin Ganga) | 1.44 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-13 06:03:35 | Glencourse (Kelani Ganga) | 10.53 | 🟢 Normal | -0.117 |  |
| 2026-12-13 06:03:06 | Putupaula (Kalu Ganga) | 0.71 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-13 06:02:40 | Nakkala (Kumbukkan Oya) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:02:39 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:02:35 | Giriulla (Maha Oya) | 1.79 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 06:02:03 | Moragaswewa (Deduru Oya) | 2.86 | 🟢 Normal | 0.709 | 🔺 Rising |
| 2026-12-13 06:01:36 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:01:29 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 06:01:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.73 | 🟢 Normal | 0.107 | 🔺 Rising |
| 2026-12-13 06:01:10 | Manampitiya (Mahaweli Ganga) | 4.45 | 🟠 Minor Flood | 0.258 | 🔺 Rising |
| 2026-12-13 06:01:10 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:00:37 | Magura (Kalu Ganga) | 2.15 | 🟢 Normal | -0.606 |  |
| 2026-12-13 06:00:19 | Wellawaya (Kirindi Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-13 05:55:42 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.72 | 🟢 Normal | 0.107 | 🔺 Rising |
| 2026-12-13 05:55:01 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.59 | 🟢 Normal | 0.107 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 06:01:10 | Manampitiya (Mahaweli Ganga) | 4.45 | 🟠 Minor Flood | 0.258 | 🔺 Rising |
| 2026-12-12 18:00:44 | Thanthirimale (Malwathu Oya) | 6.00 | 🟡 Alert | -0.071 |  |
| 2026-12-13 06:02:03 | Moragaswewa (Deduru Oya) | 2.86 | 🟢 Normal | 0.709 | 🔺 Rising |
| 2026-12-13 06:01:17 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.73 | 🟢 Normal | 0.107 | 🔺 Rising |
| 2026-12-13 06:07:42 | Weraganthota (Mahaweli Ganga) | 0.81 | 🟢 Normal | 0.069 | 🔺 Rising |
| 2026-12-13 06:09:16 | Padiyathalawa (Maduru Oya) | 1.70 | 🟢 Normal | 0.044 | 🔺 Rising |
| 2026-12-13 06:03:06 | Putupaula (Kalu Ganga) | 0.71 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-13 06:05:21 | Thaldena (Mahaweli Ganga) | 1.18 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-13 06:03:38 | Baddegama (Gin Ganga) | 1.44 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-13 06:01:29 | Thanamalwila (Kirindi Oya) | 1.12 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 06:05:40 | Badalgama (Maha Oya) | 2.93 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 06:10:02 | Panadugama (Nilwala Ganga) | 3.46 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-13 06:02:35 | Giriulla (Maha Oya) | 1.79 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 06:02:39 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:00:19 | Wellawaya (Kirindi Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:05:41 | Nakkala (Kumbukkan Oya) | 1.85 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:03:38 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:08:03 | Horowpothana (Yan Oya) | 2.29 | 🟢 Normal | 0.000 |  |
| 2026-12-12 18:02:42 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:03:52 | Pitabeddara (Nilwala Ganga) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:01:36 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:13:14 | Dunamale (Aththanagalu Oya) | 1.32 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:05:04 | Urawa (Nilwala Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:21:22 | Thalgahagoda (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:01:10 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-13 06:04:08 | Norwood (Kelani Ganga) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-13 06:09:29 | Holombuwa (Kelani Ganga) | 0.76 | 🟢 Normal | -0.010 |  |
| 2026-12-13 06:05:00 | Deraniyagala (Kelani Ganga) | 0.64 | 🟢 Normal | -0.019 |  |
| 2026-12-13 06:08:37 | Katharagama (Menik Ganga) | 0.06 | 🟢 Normal | -0.027 |  |
| 2026-12-13 06:09:50 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | -0.028 |  |
| 2026-12-13 06:05:57 | Hanwella (Kelani Ganga) | 2.72 | 🟢 Normal | -0.031 |  |
| 2026-12-13 06:08:35 | Ellagawa (Kalu Ganga) | 5.90 | 🟢 Normal | -0.036 |  |
| 2026-12-13 06:04:21 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | -0.042 |  |
| 2026-12-13 06:09:34 | Peradeniya (Mahaweli Ganga) | 3.62 | 🟢 Normal | -0.053 |  |
| 2026-12-13 06:06:28 | Nagalagam Street (Kelani Ganga) | 0.73 | 🟢 Normal | -0.066 |  |
| 2026-12-13 06:03:56 | Siyambalanduwa (Heda Oya) | 1.57 | 🟢 Normal | -0.078 |  |
| 2026-12-13 06:04:15 | Rathnapura (Kalu Ganga) | 2.02 | 🟢 Normal | -0.105 |  |
| 2026-12-13 06:03:35 | Glencourse (Kelani Ganga) | 10.53 | 🟢 Normal | -0.117 |  |
| 2026-12-13 06:00:37 | Magura (Kalu Ganga) | 2.15 | 🟢 Normal | -0.606 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)