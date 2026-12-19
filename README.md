# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--19_11:24:28-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **346,723 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **40** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 11:24:28 | Thanamalwila (Kirindi Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:22:08 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | -0.007 |  |
| 2026-12-19 11:20:27 | Urawa (Nilwala Ganga) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:12:55 | Thalgahagoda (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-19 11:09:54 | Urawa (Nilwala Ganga) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:09:24 | Glencourse (Kelani Ganga) | 9.76 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:09:16 | Holombuwa (Kelani Ganga) | 0.62 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-19 11:08:31 | Dunamale (Aththanagalu Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:07:39 | Nawalapitiya (Mahaweli Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:07:01 | Galgamuwa (Mee Oya) | 0.42 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-19 11:06:57 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:06:55 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:06:37 | Magura (Kalu Ganga) | 1.29 | 🟢 Normal | -0.009 |  |
| 2026-12-19 11:05:48 | Manampitiya (Mahaweli Ganga) | 2.55 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-19 11:05:26 | Ellagawa (Kalu Ganga) | 4.79 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:05:22 | Peradeniya (Mahaweli Ganga) | 2.51 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:05:10 | Thawalama (Gin Ganga) | 1.54 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-19 11:05:06 | Badalgama (Maha Oya) | 2.65 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:04:49 | Baddegama (Gin Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:04:14 | Padiyathalawa (Maduru Oya) | 0.98 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-19 11:04:07 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:03:46 | Thanthirimale (Malwathu Oya) | 2.05 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:03:43 | Panadugama (Nilwala Ganga) | 3.40 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-19 11:03:34 | Thaldena (Mahaweli Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:03:28 | Hanwella (Kelani Ganga) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:03:23 | Wellawaya (Kirindi Oya) | 0.96 | 🟢 Normal | -0.039 |  |
| 2026-12-19 11:02:57 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.02 | 🟢 Normal | -0.020 |  |
| 2026-12-19 11:02:53 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:02:49 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 11:02:44 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:02:42 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:02:13 | Putupaula (Kalu Ganga) | 0.49 | 🟢 Normal | -0.040 |  |
| 2026-12-19 11:02:11 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:02:08 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:02:02 | Kithulgala (Kelani Ganga) | 1.50 | 🟢 Normal | -0.135 |  |
| 2026-12-19 11:01:50 | Siyambalanduwa (Heda Oya) | 0.91 | 🟢 Normal | -0.010 |  |
| 2026-12-19 11:01:39 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:01:37 | Giriulla (Maha Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:01:17 | Moragaswewa (Deduru Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:00:14 | Weraganthota (Mahaweli Ganga) | -1.24 | 🟢 Normal | -0.102 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 11:04:14 | Padiyathalawa (Maduru Oya) | 0.98 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-19 11:05:10 | Thawalama (Gin Ganga) | 1.54 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-19 11:09:16 | Holombuwa (Kelani Ganga) | 0.62 | 🟢 Normal | 0.028 | 🔺 Rising |
| 2026-12-19 11:12:55 | Thalgahagoda (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-19 11:03:43 | Panadugama (Nilwala Ganga) | 3.40 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-19 11:07:01 | Galgamuwa (Mee Oya) | 0.42 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-19 11:05:48 | Manampitiya (Mahaweli Ganga) | 2.55 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-19 11:02:49 | Nakkala (Kumbukkan Oya) | 1.28 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 11:01:17 | Moragaswewa (Deduru Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:07:39 | Nawalapitiya (Mahaweli Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:01:39 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:01:37 | Giriulla (Maha Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:02:08 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:02:42 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:03:28 | Hanwella (Kelani Ganga) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:02:44 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:05:26 | Ellagawa (Kalu Ganga) | 4.79 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:04:49 | Baddegama (Gin Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:06:57 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:09:24 | Glencourse (Kelani Ganga) | 9.76 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:02:53 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:08:31 | Dunamale (Aththanagalu Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:03:34 | Thaldena (Mahaweli Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:02:11 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:05:06 | Badalgama (Maha Oya) | 2.65 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:06:55 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:03:46 | Thanthirimale (Malwathu Oya) | 2.05 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:05:22 | Peradeniya (Mahaweli Ganga) | 2.51 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:20:27 | Urawa (Nilwala Ganga) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:04:07 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:24:28 | Thanamalwila (Kirindi Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-19 11:22:08 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | -0.007 |  |
| 2026-12-19 11:06:37 | Magura (Kalu Ganga) | 1.29 | 🟢 Normal | -0.009 |  |
| 2026-12-19 11:01:50 | Siyambalanduwa (Heda Oya) | 0.91 | 🟢 Normal | -0.010 |  |
| 2026-12-19 11:02:57 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.02 | 🟢 Normal | -0.020 |  |
| 2026-12-19 11:03:23 | Wellawaya (Kirindi Oya) | 0.96 | 🟢 Normal | -0.039 |  |
| 2026-12-19 11:02:13 | Putupaula (Kalu Ganga) | 0.49 | 🟢 Normal | -0.040 |  |
| 2026-12-19 11:00:14 | Weraganthota (Mahaweli Ganga) | -1.24 | 🟢 Normal | -0.102 |  |
| 2026-12-19 11:02:02 | Kithulgala (Kelani Ganga) | 1.50 | 🟢 Normal | -0.135 |  |

## River Water Level Charts by Station

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)