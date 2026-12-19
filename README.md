# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--19_19:10:58-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **347,033 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **36** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 19:10:58 | Panadugama (Nilwala Ganga) | 3.73 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-19 19:10:28 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:09:53 | Manampitiya (Mahaweli Ganga) | 2.55 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:09:46 | Urawa (Nilwala Ganga) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-19 19:08:55 | Thawalama (Gin Ganga) | 1.54 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-19 19:08:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.11 | 🟢 Normal | -0.027 |  |
| 2026-12-19 19:08:35 | Padiyathalawa (Maduru Oya) | 1.05 | 🟢 Normal | -0.029 |  |
| 2026-12-19 19:08:26 | Rathnapura (Kalu Ganga) | 1.24 | 🟢 Normal | -0.009 |  |
| 2026-12-19 19:08:20 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.057 |  |
| 2026-12-19 19:08:11 | Thalgahagoda (Nilwala Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:07:51 | Kithulgala (Kelani Ganga) | 1.94 | 🟢 Normal | 0.227 | 🔺 Rising |
| 2026-12-19 19:07:50 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-19 19:06:20 | Thaldena (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:05:25 | Moragaswewa (Deduru Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:05:07 | Giriulla (Maha Oya) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-19 19:04:36 | Dunamale (Aththanagalu Oya) | 1.54 | 🟢 Normal | 0.392 | 🔺 Rising |
| 2026-12-19 19:04:25 | Hanwella (Kelani Ganga) | 1.38 | 🟢 Normal | -0.019 |  |
| 2026-12-19 19:04:24 | Nawalapitiya (Mahaweli Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:04:20 | Wellawaya (Kirindi Oya) | 0.95 | 🟢 Normal | -0.020 |  |
| 2026-12-19 19:04:09 | Magura (Kalu Ganga) | 1.27 | 🟢 Normal | -0.010 |  |
| 2026-12-19 19:04:02 | Thanamalwila (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:03:55 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:03:36 | Peradeniya (Mahaweli Ganga) | 2.44 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-19 19:02:27 | Ellagawa (Kalu Ganga) | 4.77 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:02:19 | Badalgama (Maha Oya) | 2.64 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:02:11 | Katharagama (Menik Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:02:07 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:01:59 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:01:59 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:01:55 | Glencourse (Kelani Ganga) | 9.63 | 🟢 Normal | -0.036 |  |
| 2026-12-19 19:01:54 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:01:53 | Pitabeddara (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:01:50 | Baddegama (Gin Ganga) | 1.10 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-19 19:01:46 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:01:31 | Kuda Oya (Kirindi Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:00:25 | Nakkala (Kumbukkan Oya) | 1.26 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 19:04:36 | Dunamale (Aththanagalu Oya) | 1.54 | 🟢 Normal | 0.392 | 🔺 Rising |
| 2026-12-19 19:07:51 | Kithulgala (Kelani Ganga) | 1.94 | 🟢 Normal | 0.227 | 🔺 Rising |
| 2026-12-19 19:03:36 | Peradeniya (Mahaweli Ganga) | 2.44 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-19 19:08:55 | Thawalama (Gin Ganga) | 1.54 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-19 19:07:50 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-19 19:10:58 | Panadugama (Nilwala Ganga) | 3.73 | 🟢 Normal | 0.027 | 🔺 Rising |
| 2026-12-19 19:01:50 | Baddegama (Gin Ganga) | 1.10 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-19 19:00:25 | Nakkala (Kumbukkan Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:05:25 | Moragaswewa (Deduru Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:04:24 | Nawalapitiya (Mahaweli Ganga) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:01:46 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:01:54 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | 0.000 |  |
| 2026-12-19 18:02:26 | Galgamuwa (Mee Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:01:53 | Pitabeddara (Nilwala Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:10:28 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:02:07 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:02:27 | Ellagawa (Kalu Ganga) | 4.77 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:01:59 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:01:59 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:06:20 | Thaldena (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:02:11 | Katharagama (Menik Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:02:19 | Badalgama (Maha Oya) | 2.64 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:03:55 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:09:53 | Manampitiya (Mahaweli Ganga) | 2.55 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:08:11 | Thalgahagoda (Nilwala Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:01:31 | Kuda Oya (Kirindi Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:04:02 | Thanamalwila (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-19 19:08:26 | Rathnapura (Kalu Ganga) | 1.24 | 🟢 Normal | -0.009 |  |
| 2026-12-19 19:04:09 | Magura (Kalu Ganga) | 1.27 | 🟢 Normal | -0.010 |  |
| 2026-12-19 19:05:07 | Giriulla (Maha Oya) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-19 18:01:47 | Thanthirimale (Malwathu Oya) | 1.97 | 🟢 Normal | -0.010 |  |
| 2026-12-19 19:09:46 | Urawa (Nilwala Ganga) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-12-19 19:04:25 | Hanwella (Kelani Ganga) | 1.38 | 🟢 Normal | -0.019 |  |
| 2026-12-19 19:04:20 | Wellawaya (Kirindi Oya) | 0.95 | 🟢 Normal | -0.020 |  |
| 2026-12-19 19:08:51 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.11 | 🟢 Normal | -0.027 |  |
| 2026-12-19 19:08:35 | Padiyathalawa (Maduru Oya) | 1.05 | 🟢 Normal | -0.029 |  |
| 2026-12-19 19:01:55 | Glencourse (Kelani Ganga) | 9.63 | 🟢 Normal | -0.036 |  |
| 2026-12-19 19:08:20 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.057 |  |
| 2026-12-19 18:00:09 | Weraganthota (Mahaweli Ganga) | -1.13 | 🟢 Normal | -0.073 |  |

## River Water Level Charts by Station

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)