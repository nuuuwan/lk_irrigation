# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--20_16:25:48-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **347,813 measurements** from **39** stations.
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
| 2026-12-20 16:25:48 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-12-20 16:16:46 | Baddegama (Gin Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:10:09 | Thalgahagoda (Nilwala Ganga) | 0.79 | 🟢 Normal | -0.015 |  |
| 2026-12-20 16:10:06 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | -0.005 |  |
| 2026-12-20 16:08:48 | Glencourse (Kelani Ganga) | 9.49 | 🟢 Normal | -0.067 |  |
| 2026-12-20 16:08:02 | Magura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:07:56 | Urawa (Nilwala Ganga) | 0.98 | 🟢 Normal | -0.009 |  |
| 2026-12-20 16:07:18 | Giriulla (Maha Oya) | 1.36 | 🟢 Normal | -0.009 |  |
| 2026-12-20 16:07:15 | Padiyathalawa (Maduru Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:07:14 | Putupaula (Kalu Ganga) | 0.36 | 🟢 Normal | -0.056 |  |
| 2026-12-20 16:05:59 | Peradeniya (Mahaweli Ganga) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:05:48 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:05:34 | Thawalama (Gin Ganga) | 1.46 | 🟢 Normal | -0.038 |  |
| 2026-12-20 16:04:54 | Rathnapura (Kalu Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:04:15 | Holombuwa (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:03:54 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:03:51 | Katharagama (Menik Ganga) | 0.49 | 🟢 Normal | -0.010 |  |
| 2026-12-20 16:03:40 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.92 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-20 16:03:12 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:03:11 | Thanthirimale (Malwathu Oya) | 1.92 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:03:02 | Weraganthota (Mahaweli Ganga) | -1.24 | 🟢 Normal | -0.040 |  |
| 2026-12-20 16:03:01 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:02:52 | Hanwella (Kelani Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:02:40 | Dunamale (Aththanagalu Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-20 16:02:27 | Kithulgala (Kelani Ganga) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:02:26 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | -0.021 |  |
| 2026-12-20 16:02:01 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:01:57 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:01:48 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:01:31 | Manampitiya (Mahaweli Ganga) | 2.44 | 🟢 Normal | -0.010 |  |
| 2026-12-20 16:01:31 | Ellagawa (Kalu Ganga) | 4.71 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:01:14 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:01:07 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:00:54 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:00:51 | Pitabeddara (Nilwala Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:00:23 | Nakkala (Kumbukkan Oya) | 1.25 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 16:03:40 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.92 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-20 16:25:48 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.007 | 🔺 Rising |
| 2026-12-20 16:02:27 | Kithulgala (Kelani Ganga) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:01:57 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:01:07 | Moragaswewa (Deduru Oya) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:03:01 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:01:48 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:02:01 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:08:02 | Magura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:00:51 | Pitabeddara (Nilwala Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:02:52 | Hanwella (Kelani Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:01:31 | Ellagawa (Kalu Ganga) | 4.71 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:16:46 | Baddegama (Gin Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:07:15 | Padiyathalawa (Maduru Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:03:54 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:05:48 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:00:54 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-20 15:02:36 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:04:15 | Holombuwa (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:04:54 | Rathnapura (Kalu Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:03:11 | Thanthirimale (Malwathu Oya) | 1.92 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:05:59 | Peradeniya (Mahaweli Ganga) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:03:12 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:01:14 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-20 16:10:06 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | -0.005 |  |
| 2026-12-20 16:07:56 | Urawa (Nilwala Ganga) | 0.98 | 🟢 Normal | -0.009 |  |
| 2026-12-20 16:07:18 | Giriulla (Maha Oya) | 1.36 | 🟢 Normal | -0.009 |  |
| 2026-12-20 15:07:09 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | -0.010 |  |
| 2026-12-20 16:03:51 | Katharagama (Menik Ganga) | 0.49 | 🟢 Normal | -0.010 |  |
| 2026-12-20 16:01:31 | Manampitiya (Mahaweli Ganga) | 2.44 | 🟢 Normal | -0.010 |  |
| 2026-12-20 16:00:23 | Nakkala (Kumbukkan Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-20 16:02:40 | Dunamale (Aththanagalu Oya) | 1.12 | 🟢 Normal | -0.010 |  |
| 2026-12-20 15:03:59 | Panadugama (Nilwala Ganga) | 3.67 | 🟢 Normal | -0.010 |  |
| 2026-12-20 16:10:09 | Thalgahagoda (Nilwala Ganga) | 0.79 | 🟢 Normal | -0.015 |  |
| 2026-12-20 16:02:26 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | -0.021 |  |
| 2026-12-20 16:05:34 | Thawalama (Gin Ganga) | 1.46 | 🟢 Normal | -0.038 |  |
| 2026-12-20 16:03:02 | Weraganthota (Mahaweli Ganga) | -1.24 | 🟢 Normal | -0.040 |  |
| 2026-12-20 16:07:14 | Putupaula (Kalu Ganga) | 0.36 | 🟢 Normal | -0.056 |  |
| 2026-12-20 16:08:48 | Glencourse (Kelani Ganga) | 9.49 | 🟢 Normal | -0.067 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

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

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)