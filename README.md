# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--22_13:17:26-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **349,488 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 13:17:26 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:17:11 | Magura (Kalu Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:14:21 | Padiyathalawa (Maduru Oya) | 0.89 | 🟢 Normal | -0.025 |  |
| 2026-12-22 13:12:39 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:11:08 | Badalgama (Maha Oya) | 2.45 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:08:22 | Baddegama (Gin Ganga) | 1.03 | 🟢 Normal | -0.021 |  |
| 2026-12-22 13:07:56 | Peradeniya (Mahaweli Ganga) | 1.95 | 🟢 Normal | -0.045 |  |
| 2026-12-22 13:07:36 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:07:34 | Glencourse (Kelani Ganga) | 9.39 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-22 13:07:12 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:07:02 | Rathnapura (Kalu Ganga) | 1.03 | 🟢 Normal | -0.019 |  |
| 2026-12-22 13:06:41 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:06:00 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:05:40 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:05:37 | Hanwella (Kelani Ganga) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-22 13:05:24 | Putupaula (Kalu Ganga) | 0.46 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-22 13:05:15 | Panadugama (Nilwala Ganga) | 3.04 | 🟢 Normal | -0.010 |  |
| 2026-12-22 13:05:12 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-22 13:04:37 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | -0.019 |  |
| 2026-12-22 13:04:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.84 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-22 13:03:53 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-22 13:03:25 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | -0.010 |  |
| 2026-12-22 13:03:23 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:03:22 | Weraganthota (Mahaweli Ganga) | -1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:03:15 | Thawalama (Gin Ganga) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:03:05 | Moragaswewa (Deduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:03:01 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:02:31 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-22 13:02:27 | Thaldena (Mahaweli Ganga) | 0.72 | 🟢 Normal | -0.021 |  |
| 2026-12-22 13:01:54 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:01:43 | Manampitiya (Mahaweli Ganga) | 2.11 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:01:32 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:01:18 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:01:18 | Ellagawa (Kalu Ganga) | 4.54 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:00:59 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | -0.021 |  |
| 2026-12-22 13:00:58 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:00:54 | Dunamale (Aththanagalu Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:00:08 | Thalgahagoda (Nilwala Ganga) | 0.46 | 🟢 Normal | 0.011 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-22 13:05:24 | Putupaula (Kalu Ganga) | 0.46 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-22 13:04:15 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.84 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-22 13:03:53 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-22 13:00:08 | Thalgahagoda (Nilwala Ganga) | 0.46 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-22 13:07:34 | Glencourse (Kelani Ganga) | 9.39 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-22 13:03:22 | Weraganthota (Mahaweli Ganga) | -1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:03:05 | Moragaswewa (Deduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:01:32 | Yaka Wewa (Ma Oya) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:03:23 | Giriulla (Maha Oya) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:12:39 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:01:54 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:17:11 | Magura (Kalu Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:17:26 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:01:18 | Ellagawa (Kalu Ganga) | 4.54 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:06:41 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:07:36 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:00:54 | Dunamale (Aththanagalu Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:01:18 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:11:08 | Badalgama (Maha Oya) | 2.45 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:01:43 | Manampitiya (Mahaweli Ganga) | 2.11 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:00:58 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:03:15 | Thawalama (Gin Ganga) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:06:00 | Urawa (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-22 12:06:16 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:03:01 | Thanamalwila (Kirindi Oya) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-22 13:02:31 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-22 13:05:15 | Panadugama (Nilwala Ganga) | 3.04 | 🟢 Normal | -0.010 |  |
| 2026-12-22 13:03:25 | Siyambalanduwa (Heda Oya) | 0.76 | 🟢 Normal | -0.010 |  |
| 2026-12-22 13:05:37 | Hanwella (Kelani Ganga) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-22 13:05:12 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | -0.010 |  |
| 2026-12-22 12:00:13 | Nakkala (Kumbukkan Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-22 12:02:57 | Holombuwa (Kelani Ganga) | 0.52 | 🟢 Normal | -0.010 |  |
| 2026-12-22 13:07:02 | Rathnapura (Kalu Ganga) | 1.03 | 🟢 Normal | -0.019 |  |
| 2026-12-22 13:04:37 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | -0.019 |  |
| 2026-12-22 13:00:59 | Kithulgala (Kelani Ganga) | 1.43 | 🟢 Normal | -0.021 |  |
| 2026-12-22 13:08:22 | Baddegama (Gin Ganga) | 1.03 | 🟢 Normal | -0.021 |  |
| 2026-12-22 13:02:27 | Thaldena (Mahaweli Ganga) | 0.72 | 🟢 Normal | -0.021 |  |
| 2026-12-22 13:14:21 | Padiyathalawa (Maduru Oya) | 0.89 | 🟢 Normal | -0.025 |  |
| 2026-12-22 13:07:56 | Peradeniya (Mahaweli Ganga) | 1.95 | 🟢 Normal | -0.045 |  |

## River Water Level Charts by Station

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)