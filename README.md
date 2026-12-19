# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--19_09:24:22-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **346,645 measurements** from **39** stations.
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
| 2026-12-19 09:24:22 | Dunamale (Aththanagalu Oya) | 1.24 | 🟢 Normal | -0.008 |  |
| 2026-12-19 09:11:36 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:11:20 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-19 09:10:47 | Baddegama (Gin Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:10:16 | Padiyathalawa (Maduru Oya) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-12-19 09:09:09 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | -0.034 |  |
| 2026-12-19 09:08:11 | Panadugama (Nilwala Ganga) | 3.33 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-19 09:05:43 | Galgamuwa (Mee Oya) | 0.38 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-19 09:05:27 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:05:22 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:05:08 | Putupaula (Kalu Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:05:00 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 09:04:14 | Ellagawa (Kalu Ganga) | 4.80 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:03:59 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-19 09:03:46 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:03:37 | Magura (Kalu Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:03:09 | Badalgama (Maha Oya) | 2.65 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:03:04 | Urawa (Nilwala Ganga) | 1.24 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-19 09:02:52 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:02:45 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.099 |  |
| 2026-12-19 09:02:44 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:02:36 | Hanwella (Kelani Ganga) | 1.49 | 🟢 Normal | -0.010 |  |
| 2026-12-19 09:02:33 | Glencourse (Kelani Ganga) | 9.71 | 🟢 Normal | -0.042 |  |
| 2026-12-19 09:02:29 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:02:29 | Nakkala (Kumbukkan Oya) | 1.27 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 09:02:09 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:01:48 | Thanthirimale (Malwathu Oya) | 2.06 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:01:40 | Weraganthota (Mahaweli Ganga) | -1.02 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-19 09:01:36 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.06 | 🟢 Normal | -0.083 |  |
| 2026-12-19 09:01:29 | Manampitiya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:01:27 | Moragaswewa (Deduru Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:01:23 | Nagalagam Street (Kelani Ganga) | 0.41 | 🟢 Normal | -0.051 |  |
| 2026-12-19 09:01:10 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:01:09 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | -0.011 |  |
| 2026-12-19 09:01:07 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | -0.010 |  |
| 2026-12-19 09:01:03 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:00:53 | Nawalapitiya (Mahaweli Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:00:50 | Siyambalanduwa (Heda Oya) | 0.94 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-19 09:01:40 | Weraganthota (Mahaweli Ganga) | -1.02 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-19 09:08:11 | Panadugama (Nilwala Ganga) | 3.33 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-19 09:03:04 | Urawa (Nilwala Ganga) | 1.24 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-19 09:03:59 | Thawalama (Gin Ganga) | 1.51 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-19 09:05:43 | Galgamuwa (Mee Oya) | 0.38 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-19 09:02:29 | Nakkala (Kumbukkan Oya) | 1.27 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 09:05:00 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-19 09:11:20 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-19 09:02:09 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:01:27 | Moragaswewa (Deduru Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:00:53 | Nawalapitiya (Mahaweli Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:01:10 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:01:03 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:03:37 | Magura (Kalu Ganga) | 1.30 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:03:46 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:02:52 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:04:14 | Ellagawa (Kalu Ganga) | 4.80 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:10:47 | Baddegama (Gin Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:05:22 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:02:29 | Katharagama (Menik Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:05:08 | Putupaula (Kalu Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:03:09 | Badalgama (Maha Oya) | 2.65 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:01:29 | Manampitiya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:05:27 | Rathnapura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:01:48 | Thanthirimale (Malwathu Oya) | 2.06 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:02:44 | Peradeniya (Mahaweli Ganga) | 2.50 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:11:36 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-19 08:00:39 | Thanamalwila (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-19 09:24:22 | Dunamale (Aththanagalu Oya) | 1.24 | 🟢 Normal | -0.008 |  |
| 2026-12-19 09:10:16 | Padiyathalawa (Maduru Oya) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-12-19 09:00:50 | Siyambalanduwa (Heda Oya) | 0.94 | 🟢 Normal | -0.010 |  |
| 2026-12-19 09:02:36 | Hanwella (Kelani Ganga) | 1.49 | 🟢 Normal | -0.010 |  |
| 2026-12-19 09:01:07 | Horowpothana (Yan Oya) | 2.22 | 🟢 Normal | -0.010 |  |
| 2026-12-19 09:01:09 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | -0.011 |  |
| 2026-12-19 09:09:09 | Thalgahagoda (Nilwala Ganga) | 0.55 | 🟢 Normal | -0.034 |  |
| 2026-12-19 09:02:33 | Glencourse (Kelani Ganga) | 9.71 | 🟢 Normal | -0.042 |  |
| 2026-12-19 09:01:23 | Nagalagam Street (Kelani Ganga) | 0.41 | 🟢 Normal | -0.051 |  |
| 2026-12-19 09:01:36 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.06 | 🟢 Normal | -0.083 |  |
| 2026-12-19 09:02:45 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.099 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)