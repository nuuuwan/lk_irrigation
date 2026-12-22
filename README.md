# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--22_14:34:43-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **349,529 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **41** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 14:34:43 | Nakkala (Kumbukkan Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:26:08 | Manampitiya (Mahaweli Ganga) | 2.11 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:19:16 | Baddegama (Gin Ganga) | 1.02 | 🟢 Normal | -0.008 |  |
| 2026-12-22 14:11:23 | Thawalama (Gin Ganga) | 1.40 | 🟢 Normal | -0.018 |  |
| 2026-12-22 14:10:42 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:10:14 | Magura (Kalu Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:08:12 | Thaldena (Mahaweli Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:07:15 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:06:43 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:06:42 | Badalgama (Maha Oya) | 2.44 | 🟢 Normal | -0.011 |  |
| 2026-12-22 14:06:41 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:06:27 | Panadugama (Nilwala Ganga) | 3.04 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:06:18 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:06:03 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:04:30 | Padiyathalawa (Maduru Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:04:25 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | -0.013 |  |
| 2026-12-22 14:04:10 | Dunamale (Aththanagalu Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:04:01 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:03:50 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:03:35 | Holombuwa (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:03:14 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:03:13 | Hanwella (Kelani Ganga) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-22 14:02:59 | Glencourse (Kelani Ganga) | 9.38 | 🟢 Normal | -0.011 |  |
| 2026-12-22 14:02:42 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:02:38 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-22 14:02:19 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | -0.010 |  |
| 2026-12-22 14:02:14 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:02:11 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | -0.051 |  |
| 2026-12-22 14:02:06 | Wellawaya (Kirindi Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-22 14:01:58 | Putupaula (Kalu Ganga) | 0.41 | 🟢 Normal | -0.053 |  |
| 2026-12-22 14:01:56 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:01:50 | Rathnapura (Kalu Ganga) | 0.98 | 🟢 Normal | -0.055 |  |
| 2026-12-22 14:01:43 | Thalgahagoda (Nilwala Ganga) | 0.47 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 14:01:42 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:01:37 | Moragaswewa (Deduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:01:28 | Thanamalwila (Kirindi Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-22 14:01:21 | Ellagawa (Kalu Ganga) | 4.53 | 🟢 Normal | -0.010 |  |
| 2026-12-22 14:01:17 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-22 14:01:07 | Peradeniya (Mahaweli Ganga) | 1.90 | 🟢 Normal | -0.056 |  |
| 2026-12-22 14:00:39 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.034 |  |
| 2026-12-22 14:00:20 | Weraganthota (Mahaweli Ganga) | -1.61 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 14:01:17 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-22 14:02:38 | Kithulgala (Kelani Ganga) | 1.45 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-22 14:01:43 | Thalgahagoda (Nilwala Ganga) | 0.47 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-22 14:00:20 | Weraganthota (Mahaweli Ganga) | -1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:34:43 | Nakkala (Kumbukkan Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:01:37 | Moragaswewa (Deduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:03:50 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:03:14 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:10:42 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:10:14 | Magura (Kalu Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:01:42 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:06:27 | Panadugama (Nilwala Ganga) | 3.04 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:04:30 | Padiyathalawa (Maduru Oya) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:06:43 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:01:56 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:04:10 | Dunamale (Aththanagalu Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:08:12 | Thaldena (Mahaweli Ganga) | 0.72 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:07:15 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:03:35 | Holombuwa (Kelani Ganga) | 0.52 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:26:08 | Manampitiya (Mahaweli Ganga) | 2.11 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:04:01 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:06:18 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:02:14 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:02:42 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-22 14:19:16 | Baddegama (Gin Ganga) | 1.02 | 🟢 Normal | -0.008 |  |
| 2026-12-22 14:02:19 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | -0.010 |  |
| 2026-12-22 14:01:21 | Ellagawa (Kalu Ganga) | 4.53 | 🟢 Normal | -0.010 |  |
| 2026-12-22 14:02:06 | Wellawaya (Kirindi Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-22 14:01:28 | Thanamalwila (Kirindi Oya) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-22 14:03:13 | Hanwella (Kelani Ganga) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-22 14:06:42 | Badalgama (Maha Oya) | 2.44 | 🟢 Normal | -0.011 |  |
| 2026-12-22 14:02:59 | Glencourse (Kelani Ganga) | 9.38 | 🟢 Normal | -0.011 |  |
| 2026-12-22 14:04:25 | Norwood (Kelani Ganga) | 0.70 | 🟢 Normal | -0.013 |  |
| 2026-12-22 14:11:23 | Thawalama (Gin Ganga) | 1.40 | 🟢 Normal | -0.018 |  |
| 2026-12-22 14:00:39 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.034 |  |
| 2026-12-22 14:02:11 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | -0.051 |  |
| 2026-12-22 14:01:58 | Putupaula (Kalu Ganga) | 0.41 | 🟢 Normal | -0.053 |  |
| 2026-12-22 14:01:50 | Rathnapura (Kalu Ganga) | 0.98 | 🟢 Normal | -0.055 |  |
| 2026-12-22 14:01:07 | Peradeniya (Mahaweli Ganga) | 1.90 | 🟢 Normal | -0.056 |  |

## River Water Level Charts by Station

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)