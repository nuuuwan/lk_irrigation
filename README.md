# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2027--01--01_05:19:56-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **358,144 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 05:19:56 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:19:24 | Putupaula (Kalu Ganga) | 0.50 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2027-01-01 05:18:54 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2027-01-01 05:18:00 | Horowpothana (Yan Oya) | 2.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:17:59 | Panadugama (Nilwala Ganga) | 2.99 | 🟢 Normal | -0.004 |  |
| 2027-01-01 05:16:11 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2027-01-01 05:16:09 | Thawalama (Gin Ganga) | 2.18 | 🟢 Normal | -0.152 |  |
| 2027-01-01 05:16:03 | Magura (Kalu Ganga) | 1.53 | 🟢 Normal | -0.008 |  |
| 2027-01-01 05:15:57 | Holombuwa (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:14:47 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:10:52 | Hanwella (Kelani Ganga) | 0.88 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2027-01-01 05:09:49 | Thaldena (Mahaweli Ganga) | 1.32 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2027-01-01 05:09:11 | Thanamalwila (Kirindi Oya) | 1.48 | 🟢 Normal | -0.018 |  |
| 2027-01-01 05:08:19 | Moraketiya (Walawe Ganga) | 1.78 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2027-01-01 05:07:34 | Badalgama (Maha Oya) | 2.24 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:06:11 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:06:06 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:05:15 | Siyambalanduwa (Heda Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2027-01-01 05:05:04 | Peradeniya (Mahaweli Ganga) | 1.86 | 🟢 Normal | -0.074 |  |
| 2027-01-01 05:04:52 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | -0.027 |  |
| 2027-01-01 05:04:26 | Glencourse (Kelani Ganga) | 9.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:03:25 | Manampitiya (Mahaweli Ganga) | 2.56 | 🟢 Normal | 0.003 |  |
| 2027-01-01 05:03:24 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:03:19 | Rathnapura (Kalu Ganga) | 1.30 | 🟢 Normal | -0.011 |  |
| 2027-01-01 05:02:52 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 05:02:43 | Kithulgala (Kelani Ganga) | 1.22 | 🟢 Normal | -0.339 |  |
| 2027-01-01 05:02:16 | Katharagama (Menik Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:02:09 | Moragaswewa (Deduru Oya) | 0.59 | 🟢 Normal | -0.084 |  |
| 2027-01-01 05:02:07 | Wellawaya (Kirindi Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:02:04 | Pitabeddara (Nilwala Ganga) | 0.98 | 🟢 Normal | -0.012 |  |
| 2027-01-01 05:01:09 | Ellagawa (Kalu Ganga) | 4.66 | 🟢 Normal | -0.110 |  |
| 2027-01-01 05:01:08 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:00:15 | Nakkala (Kumbukkan Oya) | 1.58 | 🟢 Normal | -0.051 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2027-01-01 03:02:37 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.48 | 🟢 Normal | 0.070 | 🔺 Rising |
| 2027-01-01 05:09:49 | Thaldena (Mahaweli Ganga) | 1.32 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2027-01-01 05:19:24 | Putupaula (Kalu Ganga) | 0.50 | 🟢 Normal | 0.051 | 🔺 Rising |
| 2027-01-01 05:10:52 | Hanwella (Kelani Ganga) | 0.88 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2027-01-01 05:16:11 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2027-01-01 05:08:19 | Moraketiya (Walawe Ganga) | 1.78 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2027-01-01 05:02:52 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2027-01-01 04:12:46 | Thalgahagoda (Nilwala Ganga) | 0.52 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2027-01-01 05:18:54 | Nawalapitiya (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2027-01-01 05:03:25 | Manampitiya (Mahaweli Ganga) | 2.56 | 🟢 Normal | 0.003 |  |
| 2027-01-01 05:02:07 | Wellawaya (Kirindi Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:19:56 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:06:11 | Giriulla (Maha Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:18:00 | Horowpothana (Yan Oya) | 2.38 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:18 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:03:24 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2027-01-01 04:31:50 | Baddegama (Gin Ganga) | 1.71 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:01:08 | Padiyathalawa (Maduru Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:04:26 | Glencourse (Kelani Ganga) | 9.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:14:47 | Dunamale (Aththanagalu Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:02:16 | Katharagama (Menik Ganga) | 0.34 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:07:34 | Badalgama (Maha Oya) | 2.24 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:15:57 | Holombuwa (Kelani Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:18 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:06:06 | Urawa (Nilwala Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2027-01-01 05:17:59 | Panadugama (Nilwala Ganga) | 2.99 | 🟢 Normal | -0.004 |  |
| 2027-01-01 05:16:03 | Magura (Kalu Ganga) | 1.53 | 🟢 Normal | -0.008 |  |
| 2027-01-01 05:05:15 | Siyambalanduwa (Heda Oya) | 1.35 | 🟢 Normal | -0.010 |  |
| 2027-01-01 05:03:19 | Rathnapura (Kalu Ganga) | 1.30 | 🟢 Normal | -0.011 |  |
| 2027-01-01 05:02:04 | Pitabeddara (Nilwala Ganga) | 0.98 | 🟢 Normal | -0.012 |  |
| 2027-01-01 05:09:11 | Thanamalwila (Kirindi Oya) | 1.48 | 🟢 Normal | -0.018 |  |
| 2027-01-01 05:04:52 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | -0.027 |  |
| 2027-01-01 05:00:15 | Nakkala (Kumbukkan Oya) | 1.58 | 🟢 Normal | -0.051 |  |
| 2027-01-01 05:05:04 | Peradeniya (Mahaweli Ganga) | 1.86 | 🟢 Normal | -0.074 |  |
| 2027-01-01 05:02:09 | Moragaswewa (Deduru Oya) | 0.59 | 🟢 Normal | -0.084 |  |
| 2027-01-01 05:01:09 | Ellagawa (Kalu Ganga) | 4.66 | 🟢 Normal | -0.110 |  |
| 2027-01-01 05:16:09 | Thawalama (Gin Ganga) | 2.18 | 🟢 Normal | -0.152 |  |
| 2027-01-01 05:02:43 | Kithulgala (Kelani Ganga) | 1.22 | 🟢 Normal | -0.339 |  |
| 2026-12-31 18:00:51 | Weraganthota (Mahaweli Ganga) | -0.61 | 🟢 Normal | -7.875 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)