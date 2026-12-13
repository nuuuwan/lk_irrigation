# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--13_19:17:23-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **341,657 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 19:17:23 | Thalgahagoda (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-13 19:14:11 | Magura (Kalu Ganga) | 2.97 | 🟢 Normal | 0.216 | 🔺 Rising |
| 2026-12-13 19:12:11 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.64 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-13 19:08:30 | Ellagawa (Kalu Ganga) | 5.48 | 🟢 Normal | -0.055 |  |
| 2026-12-13 19:07:59 | Badalgama (Maha Oya) | 3.05 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-13 19:07:58 | Moragaswewa (Deduru Oya) | 3.91 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-13 19:07:52 | Peradeniya (Mahaweli Ganga) | 3.35 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-13 19:07:05 | Panadugama (Nilwala Ganga) | 3.36 | 🟢 Normal | -0.019 |  |
| 2026-12-13 19:07:00 | Thaldena (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-13 19:06:35 | Rathnapura (Kalu Ganga) | 2.05 | 🟢 Normal | 0.191 | 🔺 Rising |
| 2026-12-13 19:06:28 | Kithulgala (Kelani Ganga) | 2.08 | 🟢 Normal | 0.408 | 🔺 Rising |
| 2026-12-13 19:05:55 | Baddegama (Gin Ganga) | 1.30 | 🟢 Normal | -0.010 |  |
| 2026-12-13 19:05:35 | Holombuwa (Kelani Ganga) | 0.90 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-13 19:05:22 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-13 19:05:21 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-13 19:05:11 | Manampitiya (Mahaweli Ganga) | 4.17 | 🟡 Alert | -0.176 |  |
| 2026-12-13 19:04:42 | Nawalapitiya (Mahaweli Ganga) | 1.72 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 19:04:39 | Horowpothana (Yan Oya) | 2.37 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 19:04:21 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 19:04:07 | Giriulla (Maha Oya) | 1.77 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 19:03:56 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 19:03:55 | Thawalama (Gin Ganga) | 1.87 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-13 19:03:53 | Deraniyagala (Kelani Ganga) | 0.73 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-13 19:03:35 | Glencourse (Kelani Ganga) | 10.01 | 🟢 Normal | 0.305 | 🔺 Rising |
| 2026-12-13 19:03:00 | Hanwella (Kelani Ganga) | 1.83 | 🟢 Normal | -0.060 |  |
| 2026-12-13 19:02:55 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | -0.029 |  |
| 2026-12-13 19:02:18 | Dunamale (Aththanagalu Oya) | 1.33 | 🟢 Normal | -0.018 |  |
| 2026-12-13 19:02:09 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.089 |  |
| 2026-12-13 19:01:50 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-13 19:01:42 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 19:01:35 | Padiyathalawa (Maduru Oya) | 1.17 | 🟢 Normal | -0.017 |  |
| 2026-12-13 19:01:27 | Moraketiya (Walawe Ganga) | 1.07 | 🟢 Normal | -0.010 |  |
| 2026-12-13 19:01:09 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-13 19:01:04 | Wellawaya (Kirindi Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-13 19:00:43 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.010 |  |
| 2026-12-13 19:00:23 | Nakkala (Kumbukkan Oya) | 1.60 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-13 19:05:11 | Manampitiya (Mahaweli Ganga) | 4.17 | 🟡 Alert | -0.176 |  |
| 2026-12-13 19:06:28 | Kithulgala (Kelani Ganga) | 2.08 | 🟢 Normal | 0.408 | 🔺 Rising |
| 2026-12-13 19:03:35 | Glencourse (Kelani Ganga) | 10.01 | 🟢 Normal | 0.305 | 🔺 Rising |
| 2026-12-13 19:14:11 | Magura (Kalu Ganga) | 2.97 | 🟢 Normal | 0.216 | 🔺 Rising |
| 2026-12-13 19:06:35 | Rathnapura (Kalu Ganga) | 2.05 | 🟢 Normal | 0.191 | 🔺 Rising |
| 2026-12-13 19:05:35 | Holombuwa (Kelani Ganga) | 0.90 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-13 19:03:55 | Thawalama (Gin Ganga) | 1.87 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-13 18:04:09 | Galgamuwa (Mee Oya) | 1.12 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-13 19:12:11 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.64 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-13 19:03:53 | Deraniyagala (Kelani Ganga) | 0.73 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-13 19:07:59 | Badalgama (Maha Oya) | 3.05 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-13 18:04:03 | Weraganthota (Mahaweli Ganga) | -0.45 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-13 19:07:58 | Moragaswewa (Deduru Oya) | 3.91 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-13 19:04:39 | Horowpothana (Yan Oya) | 2.37 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 19:04:07 | Giriulla (Maha Oya) | 1.77 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-13 19:07:00 | Thaldena (Mahaweli Ganga) | 1.04 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-13 19:07:52 | Peradeniya (Mahaweli Ganga) | 3.35 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-13 19:04:21 | Urawa (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 19:04:42 | Nawalapitiya (Mahaweli Ganga) | 1.72 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 19:03:56 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-13 19:01:04 | Wellawaya (Kirindi Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-13 19:00:23 | Nakkala (Kumbukkan Oya) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-13 19:01:42 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-13 19:05:21 | Norwood (Kelani Ganga) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-13 19:05:22 | Katharagama (Menik Ganga) | -0.05 | 🟢 Normal | 0.000 |  |
| 2026-12-13 19:17:23 | Thalgahagoda (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-13 19:01:09 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-13 19:01:50 | Thanamalwila (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-13 19:05:55 | Baddegama (Gin Ganga) | 1.30 | 🟢 Normal | -0.010 |  |
| 2026-12-13 19:01:27 | Moraketiya (Walawe Ganga) | 1.07 | 🟢 Normal | -0.010 |  |
| 2026-12-13 19:00:43 | Pitabeddara (Nilwala Ganga) | 1.02 | 🟢 Normal | -0.010 |  |
| 2026-12-13 19:01:35 | Padiyathalawa (Maduru Oya) | 1.17 | 🟢 Normal | -0.017 |  |
| 2026-12-13 19:02:18 | Dunamale (Aththanagalu Oya) | 1.33 | 🟢 Normal | -0.018 |  |
| 2026-12-13 19:07:05 | Panadugama (Nilwala Ganga) | 3.36 | 🟢 Normal | -0.019 |  |
| 2026-12-13 19:02:55 | Putupaula (Kalu Ganga) | 0.75 | 🟢 Normal | -0.029 |  |
| 2026-12-13 18:02:28 | Thanthirimale (Malwathu Oya) | 2.60 | 🟢 Normal | -0.040 |  |
| 2026-12-13 19:08:30 | Ellagawa (Kalu Ganga) | 5.48 | 🟢 Normal | -0.055 |  |
| 2026-12-13 19:03:00 | Hanwella (Kelani Ganga) | 1.83 | 🟢 Normal | -0.060 |  |
| 2026-12-13 19:02:09 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.089 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)