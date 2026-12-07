# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--07_05:21:32-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **335,746 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Manampitiya — Minor Flood; 🟠 Panadugama — Minor Flood; 🟡 Thalgahagoda — Alert; 🟡 Horowpothana — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 05:21:32 | Badalgama (Maha Oya) | 4.25 | 🟢 Normal | 0.144 | 🔺 Rising |
| 2026-12-07 05:11:42 | Magura (Kalu Ganga) | 2.21 | 🟢 Normal | -0.023 |  |
| 2026-12-07 05:10:40 | Thaldena (Mahaweli Ganga) | 1.65 | 🟢 Normal | -0.027 |  |
| 2026-12-07 05:08:47 | Katharagama (Menik Ganga) | 0.36 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-07 05:08:14 | Rathnapura (Kalu Ganga) | 2.14 | 🟢 Normal | -0.029 |  |
| 2026-12-07 05:07:52 | Thalgahagoda (Nilwala Ganga) | 1.63 | 🟡 Alert | 0.027 | 🔺 Rising |
| 2026-12-07 05:07:22 | Thanamalwila (Kirindi Oya) | 1.20 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-07 05:07:18 | Hanwella (Kelani Ganga) | 2.52 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-07 05:06:59 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.064 |  |
| 2026-12-07 05:06:32 | Baddegama (Gin Ganga) | 2.66 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 05:06:30 | Peradeniya (Mahaweli Ganga) | 3.48 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-07 05:05:41 | Holombuwa (Kelani Ganga) | 1.02 | 🟢 Normal | -0.009 |  |
| 2026-12-07 05:04:48 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-07 05:04:46 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | -0.039 |  |
| 2026-12-07 05:04:45 | Ellagawa (Kalu Ganga) | 6.15 | 🟢 Normal | 0.000 |  |
| 2026-12-07 05:04:15 | Nawalapitiya (Mahaweli Ganga) | 1.50 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-07 05:03:53 | Pitabeddara (Nilwala Ganga) | 2.40 | 🟢 Normal | -0.191 |  |
| 2026-12-07 05:03:46 | Manampitiya (Mahaweli Ganga) | 4.67 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 05:03:41 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-07 05:03:40 | Nakkala (Kumbukkan Oya) | 2.48 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-07 05:03:34 | Urawa (Nilwala Ganga) | 1.30 | 🟢 Normal | -0.214 |  |
| 2026-12-07 05:03:27 | Kithulgala (Kelani Ganga) | 1.25 | 🟢 Normal | -0.239 |  |
| 2026-12-07 05:03:27 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-07 05:03:13 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-07 05:02:57 | Panadugama (Nilwala Ganga) | 6.21 | 🟠 Minor Flood | -0.023 |  |
| 2026-12-07 05:02:34 | Putupaula (Kalu Ganga) | 0.88 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-07 05:02:30 | Moraketiya (Walawe Ganga) | 2.08 | 🟢 Normal | -0.030 |  |
| 2026-12-07 05:01:59 | Giriulla (Maha Oya) | 2.80 | 🟢 Normal | -0.260 |  |
| 2026-12-07 05:01:48 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-07 05:01:31 | Moragaswewa (Deduru Oya) | 4.18 | 🟢 Normal | -0.069 |  |
| 2026-12-07 05:01:21 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-07 05:01:14 | Thawalama (Gin Ganga) | 2.99 | 🟢 Normal | -0.194 |  |
| 2026-12-07 05:01:13 | Padiyathalawa (Maduru Oya) | 2.30 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-07 05:03:46 | Manampitiya (Mahaweli Ganga) | 4.67 | 🟠 Minor Flood | 0.000 |  |
| 2026-12-07 05:02:57 | Panadugama (Nilwala Ganga) | 6.21 | 🟠 Minor Flood | -0.023 |  |
| 2026-12-07 05:07:52 | Thalgahagoda (Nilwala Ganga) | 1.63 | 🟡 Alert | 0.027 | 🔺 Rising |
| 2026-12-07 04:44:37 | Horowpothana (Yan Oya) | 6.08 | 🟡 Alert | 0.000 |  |
| 2026-12-06 18:02:00 | Weraganthota (Mahaweli Ganga) | 1.65 | 🟢 Normal | 0.921 | 🔺 Rising |
| 2026-12-07 05:01:01 | Siyambalanduwa (Heda Oya) | 4.03 | 🟢 Normal | 0.308 | 🔺 Rising |
| 2026-12-07 04:01:01 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.41 | 🟢 Normal | 0.152 | 🔺 Rising |
| 2026-12-07 05:21:32 | Badalgama (Maha Oya) | 4.25 | 🟢 Normal | 0.144 | 🔺 Rising |
| 2026-12-07 05:06:30 | Peradeniya (Mahaweli Ganga) | 3.48 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-07 05:04:15 | Nawalapitiya (Mahaweli Ganga) | 1.50 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-07 05:02:34 | Putupaula (Kalu Ganga) | 0.88 | 🟢 Normal | 0.066 | 🔺 Rising |
| 2026-12-07 05:08:47 | Katharagama (Menik Ganga) | 0.36 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-07 05:03:40 | Nakkala (Kumbukkan Oya) | 2.48 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-07 05:07:18 | Hanwella (Kelani Ganga) | 2.52 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-07 05:07:22 | Thanamalwila (Kirindi Oya) | 1.20 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-07 05:06:32 | Baddegama (Gin Ganga) | 2.66 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-07 05:03:41 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-07 05:01:48 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-07 05:04:45 | Ellagawa (Kalu Ganga) | 6.15 | 🟢 Normal | 0.000 |  |
| 2026-12-07 05:01:13 | Padiyathalawa (Maduru Oya) | 2.30 | 🟢 Normal | 0.000 |  |
| 2026-12-07 05:03:27 | Dunamale (Aththanagalu Oya) | 2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-06 18:14:00 | Thanthirimale (Malwathu Oya) | 2.08 | 🟢 Normal | 0.000 |  |
| 2026-12-07 05:04:48 | Kuda Oya (Kirindi Oya) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-07 05:05:41 | Holombuwa (Kelani Ganga) | 1.02 | 🟢 Normal | -0.009 |  |
| 2026-12-06 17:08:27 | Galgamuwa (Mee Oya) | 0.73 | 🟢 Normal | -0.018 |  |
| 2026-12-07 05:11:42 | Magura (Kalu Ganga) | 2.21 | 🟢 Normal | -0.023 |  |
| 2026-12-07 05:10:40 | Thaldena (Mahaweli Ganga) | 1.65 | 🟢 Normal | -0.027 |  |
| 2026-12-07 05:08:14 | Rathnapura (Kalu Ganga) | 2.14 | 🟢 Normal | -0.029 |  |
| 2026-12-07 05:02:30 | Moraketiya (Walawe Ganga) | 2.08 | 🟢 Normal | -0.030 |  |
| 2026-12-07 05:04:46 | Deraniyagala (Kelani Ganga) | 0.71 | 🟢 Normal | -0.039 |  |
| 2026-12-07 05:06:59 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.064 |  |
| 2026-12-07 05:01:31 | Moragaswewa (Deduru Oya) | 4.18 | 🟢 Normal | -0.069 |  |
| 2026-12-07 04:01:07 | Glencourse (Kelani Ganga) | 10.80 | 🟢 Normal | -0.112 |  |
| 2026-12-07 05:03:53 | Pitabeddara (Nilwala Ganga) | 2.40 | 🟢 Normal | -0.191 |  |
| 2026-12-07 05:01:14 | Thawalama (Gin Ganga) | 2.99 | 🟢 Normal | -0.194 |  |
| 2026-12-07 05:03:34 | Urawa (Nilwala Ganga) | 1.30 | 🟢 Normal | -0.214 |  |
| 2026-12-07 05:03:27 | Kithulgala (Kelani Ganga) | 1.25 | 🟢 Normal | -0.239 |  |
| 2026-12-07 05:01:59 | Giriulla (Maha Oya) | 2.80 | 🟢 Normal | -0.260 |  |
| 2026-12-07 04:12:18 | Norwood (Kelani Ganga) | 0.94 | 🟢 Normal | -36.000 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)