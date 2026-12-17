# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--17_12:17:47-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **344,963 measurements** from **39** stations.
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
| 2026-12-17 12:17:47 | Panadugama (Nilwala Ganga) | 3.44 | 🟢 Normal | 38.849 | 🔺 Rising |
| 2026-12-17 12:15:52 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | -0.009 |  |
| 2026-12-17 12:15:37 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:13:09 | Panadugama (Nilwala Ganga) | 0.44 | 🟢 Normal | 38.849 | 🔺 Rising |
| 2026-12-17 12:10:35 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:10:28 | Thalgahagoda (Nilwala Ganga) | 0.66 | 🟢 Normal | -0.018 |  |
| 2026-12-17 12:09:14 | Putupaula (Kalu Ganga) | 0.65 | 🟢 Normal | -0.065 |  |
| 2026-12-17 12:07:54 | Deraniyagala (Kelani Ganga) | 0.70 | 🟢 Normal | -0.055 |  |
| 2026-12-17 12:07:36 | Dunamale (Aththanagalu Oya) | 1.98 | 🟢 Normal | -0.021 |  |
| 2026-12-17 12:07:21 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-17 12:07:10 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.031 |  |
| 2026-12-17 12:06:47 | Glencourse (Kelani Ganga) | 10.14 | 🟢 Normal | -0.019 |  |
| 2026-12-17 12:06:46 | Holombuwa (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:06:10 | Urawa (Nilwala Ganga) | 0.92 | 🟢 Normal | -0.021 |  |
| 2026-12-17 12:05:27 | Katharagama (Menik Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:05:15 | Baddegama (Gin Ganga) | 1.45 | 🟢 Normal | -0.096 |  |
| 2026-12-17 12:05:01 | Badalgama (Maha Oya) | 2.81 | 🟢 Normal | -0.010 |  |
| 2026-12-17 12:04:57 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | -0.051 |  |
| 2026-12-17 12:04:47 | Rathnapura (Kalu Ganga) | 1.52 | 🟢 Normal | -0.012 |  |
| 2026-12-17 12:04:36 | Padiyathalawa (Maduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:04:00 | Galgamuwa (Mee Oya) | 1.02 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-17 12:03:58 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:03:40 | Thawalama (Gin Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:03:40 | Moragaswewa (Deduru Oya) | 1.55 | 🟢 Normal | -0.028 |  |
| 2026-12-17 12:03:35 | Giriulla (Maha Oya) | 1.56 | 🟢 Normal | -0.012 |  |
| 2026-12-17 12:03:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.68 | 🟢 Normal | -0.030 |  |
| 2026-12-17 12:03:21 | Ellagawa (Kalu Ganga) | 5.25 | 🟢 Normal | -0.030 |  |
| 2026-12-17 12:02:50 | Manampitiya (Mahaweli Ganga) | 2.78 | 🟢 Normal | -0.021 |  |
| 2026-12-17 12:02:30 | Hanwella (Kelani Ganga) | 1.89 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:02:29 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:02:01 | Wellawaya (Kirindi Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:01:48 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:01:45 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:01:43 | Thanthirimale (Malwathu Oya) | 2.11 | 🟢 Normal | -0.020 |  |
| 2026-12-17 12:01:36 | Weraganthota (Mahaweli Ganga) | -1.44 | 🟢 Normal | -0.050 |  |
| 2026-12-17 12:01:22 | Peradeniya (Mahaweli Ganga) | 2.80 | 🟢 Normal | -0.083 |  |
| 2026-12-17 12:01:10 | Nakkala (Kumbukkan Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:00:57 | Siyambalanduwa (Heda Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:00:49 | Thaldena (Mahaweli Ganga) | 0.77 | 🟢 Normal | -0.020 |  |
| 2026-12-17 12:00:14 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:00:07 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 12:17:47 | Panadugama (Nilwala Ganga) | 3.44 | 🟢 Normal | 38.849 | 🔺 Rising |
| 2026-12-17 12:04:00 | Galgamuwa (Mee Oya) | 1.02 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-17 12:07:21 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-17 12:02:01 | Wellawaya (Kirindi Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:01:10 | Nakkala (Kumbukkan Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:01:48 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:00:07 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:03:58 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:15:37 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:02:30 | Hanwella (Kelani Ganga) | 1.89 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:04:36 | Padiyathalawa (Maduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:00:14 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:00:57 | Siyambalanduwa (Heda Oya) | 0.92 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:05:27 | Katharagama (Menik Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:06:46 | Holombuwa (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:03:40 | Thawalama (Gin Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:10:35 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:01:45 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-17 12:15:52 | Horowpothana (Yan Oya) | 2.13 | 🟢 Normal | -0.009 |  |
| 2026-12-17 12:05:01 | Badalgama (Maha Oya) | 2.81 | 🟢 Normal | -0.010 |  |
| 2026-12-17 12:03:35 | Giriulla (Maha Oya) | 1.56 | 🟢 Normal | -0.012 |  |
| 2026-12-17 12:04:47 | Rathnapura (Kalu Ganga) | 1.52 | 🟢 Normal | -0.012 |  |
| 2026-12-17 12:10:28 | Thalgahagoda (Nilwala Ganga) | 0.66 | 🟢 Normal | -0.018 |  |
| 2026-12-17 12:06:47 | Glencourse (Kelani Ganga) | 10.14 | 🟢 Normal | -0.019 |  |
| 2026-12-17 12:01:43 | Thanthirimale (Malwathu Oya) | 2.11 | 🟢 Normal | -0.020 |  |
| 2026-12-17 12:00:49 | Thaldena (Mahaweli Ganga) | 0.77 | 🟢 Normal | -0.020 |  |
| 2026-12-17 12:06:10 | Urawa (Nilwala Ganga) | 0.92 | 🟢 Normal | -0.021 |  |
| 2026-12-17 12:02:50 | Manampitiya (Mahaweli Ganga) | 2.78 | 🟢 Normal | -0.021 |  |
| 2026-12-17 12:07:36 | Dunamale (Aththanagalu Oya) | 1.98 | 🟢 Normal | -0.021 |  |
| 2026-12-17 12:03:40 | Moragaswewa (Deduru Oya) | 1.55 | 🟢 Normal | -0.028 |  |
| 2026-12-17 12:03:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.68 | 🟢 Normal | -0.030 |  |
| 2026-12-17 12:03:21 | Ellagawa (Kalu Ganga) | 5.25 | 🟢 Normal | -0.030 |  |
| 2026-12-17 12:07:10 | Nagalagam Street (Kelani Ganga) | 0.27 | 🟢 Normal | -0.031 |  |
| 2026-12-17 12:01:36 | Weraganthota (Mahaweli Ganga) | -1.44 | 🟢 Normal | -0.050 |  |
| 2026-12-17 12:04:57 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | -0.051 |  |
| 2026-12-17 12:07:54 | Deraniyagala (Kelani Ganga) | 0.70 | 🟢 Normal | -0.055 |  |
| 2026-12-17 12:09:14 | Putupaula (Kalu Ganga) | 0.65 | 🟢 Normal | -0.065 |  |
| 2026-12-17 12:01:22 | Peradeniya (Mahaweli Ganga) | 2.80 | 🟢 Normal | -0.083 |  |
| 2026-12-17 12:05:15 | Baddegama (Gin Ganga) | 1.45 | 🟢 Normal | -0.096 |  |

## River Water Level Charts by Station

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)