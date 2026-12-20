# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--20_05:29:10-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **347,383 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **31** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 05:29:10 | Panadugama (Nilwala Ganga) | 3.84 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-12-20 05:17:30 | Holombuwa (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:17:18 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | -0.067 |  |
| 2026-12-20 05:17:03 | Magura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:16:47 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | -0.005 |  |
| 2026-12-20 05:14:19 | Thalgahagoda (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-20 05:13:51 | Ellagawa (Kalu Ganga) | 4.80 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-20 05:10:58 | Baddegama (Gin Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:09:02 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-20 05:08:51 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.063 |  |
| 2026-12-20 05:07:05 | Putupaula (Kalu Ganga) | 0.44 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-20 05:06:22 | Urawa (Nilwala Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:06:05 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.060 |  |
| 2026-12-20 05:05:13 | Giriulla (Maha Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:05:10 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:05:02 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:05:00 | Hanwella (Kelani Ganga) | 1.38 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-20 05:04:59 | Manampitiya (Mahaweli Ganga) | 2.51 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:04:24 | Badalgama (Maha Oya) | 2.61 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:04:01 | Glencourse (Kelani Ganga) | 9.71 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-20 05:03:01 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 05:02:31 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:02:24 | Dunamale (Aththanagalu Oya) | 1.20 | 🟢 Normal | 1.221 | 🔺 Rising |
| 2026-12-20 05:02:06 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | -0.010 |  |
| 2026-12-20 05:01:59 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:01:46 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-20 05:01:44 | Thanamalwila (Kirindi Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:01:23 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:00:58 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 05:00:46 | Peradeniya (Mahaweli Ganga) | 2.37 | 🟢 Normal | -0.010 |  |
| 2026-12-20 05:00:19 | Padiyathalawa (Maduru Oya) | 0.96 | 🟢 Normal | -0.096 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 05:02:24 | Dunamale (Aththanagalu Oya) | 1.20 | 🟢 Normal | 1.221 | 🔺 Rising |
| 2026-12-20 04:02:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.38 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-20 05:04:01 | Glencourse (Kelani Ganga) | 9.71 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-20 05:07:05 | Putupaula (Kalu Ganga) | 0.44 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-20 05:13:51 | Ellagawa (Kalu Ganga) | 4.80 | 🟢 Normal | 0.034 | 🔺 Rising |
| 2026-12-20 05:14:19 | Thalgahagoda (Nilwala Ganga) | 0.85 | 🟢 Normal | 0.033 | 🔺 Rising |
| 2026-12-20 05:05:00 | Hanwella (Kelani Ganga) | 1.38 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-20 05:09:02 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-20 05:01:46 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-20 05:00:58 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 05:03:01 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 05:29:10 | Panadugama (Nilwala Ganga) | 3.84 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-12-20 05:02:31 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:05:02 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:09:25 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:01:59 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:05:13 | Giriulla (Maha Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-19 18:02:26 | Galgamuwa (Mee Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:17:03 | Magura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:04:55 | Pitabeddara (Nilwala Ganga) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:21:03 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:10:58 | Baddegama (Gin Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:05:10 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:01:23 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:04:24 | Badalgama (Maha Oya) | 2.61 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:17:30 | Holombuwa (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:04:59 | Manampitiya (Mahaweli Ganga) | 2.51 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:06:22 | Urawa (Nilwala Ganga) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:01:44 | Thanamalwila (Kirindi Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-20 05:16:47 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | -0.005 |  |
| 2026-12-19 18:01:47 | Thanthirimale (Malwathu Oya) | 1.97 | 🟢 Normal | -0.010 |  |
| 2026-12-20 05:00:46 | Peradeniya (Mahaweli Ganga) | 2.37 | 🟢 Normal | -0.010 |  |
| 2026-12-20 05:02:06 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | -0.010 |  |
| 2026-12-20 04:09:39 | Rathnapura (Kalu Ganga) | 1.24 | 🟢 Normal | -0.019 |  |
| 2026-12-20 05:06:05 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.060 |  |
| 2026-12-20 05:08:51 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.063 |  |
| 2026-12-20 05:17:18 | Thawalama (Gin Ganga) | 1.70 | 🟢 Normal | -0.067 |  |
| 2026-12-19 18:00:09 | Weraganthota (Mahaweli Ganga) | -1.13 | 🟢 Normal | -0.073 |  |
| 2026-12-20 05:00:19 | Padiyathalawa (Maduru Oya) | 0.96 | 🟢 Normal | -0.096 |  |

## River Water Level Charts by Station

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)