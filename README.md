# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--01_15:31:14-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **330,756 measurements** from **39** stations.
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
| 2026-12-01 15:31:14 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:10:08 | Baddegama (Gin Ganga) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:09:17 | Baddegama (Gin Ganga) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:09:02 | Ellagawa (Kalu Ganga) | 5.21 | 🟢 Normal | -0.028 |  |
| 2026-12-01 15:09:01 | Thalgahagoda (Nilwala Ganga) | 1.26 | 🟢 Normal | -0.023 |  |
| 2026-12-01 15:08:54 | Kithulgala (Kelani Ganga) | 1.76 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-01 15:08:48 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | -0.049 |  |
| 2026-12-01 15:06:58 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-01 15:06:10 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:06:04 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | -0.009 |  |
| 2026-12-01 15:05:49 | Glencourse (Kelani Ganga) | 9.85 | 🟢 Normal | -0.049 |  |
| 2026-12-01 15:05:47 | Urawa (Nilwala Ganga) | 0.95 | 🟢 Normal | -0.012 |  |
| 2026-12-01 15:05:43 | Badalgama (Maha Oya) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:05:40 | Galgamuwa (Mee Oya) | 0.14 | 🟢 Normal | -0.010 |  |
| 2026-12-01 15:05:04 | Peradeniya (Mahaweli Ganga) | 2.43 | 🟢 Normal | -0.069 |  |
| 2026-12-01 15:04:48 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:04:46 | Panadugama (Nilwala Ganga) | 4.55 | 🟢 Normal | -0.020 |  |
| 2026-12-01 15:04:38 | Rathnapura (Kalu Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:04:31 | Holombuwa (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:04:16 | Dunamale (Aththanagalu Oya) | 1.99 | 🟢 Normal | -0.010 |  |
| 2026-12-01 15:03:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.45 | 🟢 Normal | -0.029 |  |
| 2026-12-01 15:03:30 | Giriulla (Maha Oya) | 1.41 | 🟢 Normal | -0.010 |  |
| 2026-12-01 15:03:28 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:03:28 | Thawalama (Gin Ganga) | 1.78 | 🟢 Normal | -0.010 |  |
| 2026-12-01 15:03:14 | Hanwella (Kelani Ganga) | 1.65 | 🟢 Normal | -0.010 |  |
| 2026-12-01 15:03:08 | Putupaula (Kalu Ganga) | 0.72 | 🟢 Normal | -0.020 |  |
| 2026-12-01 15:02:59 | Horowpothana (Yan Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:02:55 | Magura (Kalu Ganga) | 1.99 | 🟢 Normal | -0.034 |  |
| 2026-12-01 15:02:45 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-01 15:02:42 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:02:25 | Thanthirimale (Malwathu Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:02:17 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:01:41 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | -0.022 |  |
| 2026-12-01 15:01:41 | Siyambalanduwa (Heda Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:01:24 | Manampitiya (Mahaweli Ganga) | 1.10 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-01 15:01:22 | Thaldena (Mahaweli Ganga) | 0.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 15:01:20 | Pitabeddara (Nilwala Ganga) | 1.33 | 🟢 Normal | -0.020 |  |
| 2026-12-01 15:01:19 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:01:14 | Moragaswewa (Deduru Oya) | 0.55 | 🟢 Normal | -0.010 |  |
| 2026-12-01 15:00:22 | Nakkala (Kumbukkan Oya) | 0.80 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 15:06:58 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.056 | 🔺 Rising |
| 2026-12-01 15:08:54 | Kithulgala (Kelani Ganga) | 1.76 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-01 15:01:24 | Manampitiya (Mahaweli Ganga) | 1.10 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-01 15:01:22 | Thaldena (Mahaweli Ganga) | 0.43 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-01 15:01:19 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:00:22 | Nakkala (Kumbukkan Oya) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:02:42 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:31:14 | Yaka Wewa (Ma Oya) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:02:59 | Horowpothana (Yan Oya) | 1.90 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:02:17 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:10:08 | Baddegama (Gin Ganga) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:03:28 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:01:41 | Siyambalanduwa (Heda Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:04:48 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:05:43 | Badalgama (Maha Oya) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:04:31 | Holombuwa (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:04:38 | Rathnapura (Kalu Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:02:25 | Thanthirimale (Malwathu Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:06:10 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:06:04 | Deraniyagala (Kelani Ganga) | 0.60 | 🟢 Normal | -0.009 |  |
| 2026-12-01 15:05:40 | Galgamuwa (Mee Oya) | 0.14 | 🟢 Normal | -0.010 |  |
| 2026-12-01 15:03:30 | Giriulla (Maha Oya) | 1.41 | 🟢 Normal | -0.010 |  |
| 2026-12-01 15:03:14 | Hanwella (Kelani Ganga) | 1.65 | 🟢 Normal | -0.010 |  |
| 2026-12-01 15:02:45 | Wellawaya (Kirindi Oya) | 1.20 | 🟢 Normal | -0.010 |  |
| 2026-12-01 15:04:16 | Dunamale (Aththanagalu Oya) | 1.99 | 🟢 Normal | -0.010 |  |
| 2026-12-01 15:01:14 | Moragaswewa (Deduru Oya) | 0.55 | 🟢 Normal | -0.010 |  |
| 2026-12-01 15:03:28 | Thawalama (Gin Ganga) | 1.78 | 🟢 Normal | -0.010 |  |
| 2026-12-01 15:05:47 | Urawa (Nilwala Ganga) | 0.95 | 🟢 Normal | -0.012 |  |
| 2026-12-01 15:04:46 | Panadugama (Nilwala Ganga) | 4.55 | 🟢 Normal | -0.020 |  |
| 2026-12-01 15:01:20 | Pitabeddara (Nilwala Ganga) | 1.33 | 🟢 Normal | -0.020 |  |
| 2026-12-01 15:03:08 | Putupaula (Kalu Ganga) | 0.72 | 🟢 Normal | -0.020 |  |
| 2026-12-01 15:01:41 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | -0.022 |  |
| 2026-12-01 15:09:01 | Thalgahagoda (Nilwala Ganga) | 1.26 | 🟢 Normal | -0.023 |  |
| 2026-12-01 15:09:02 | Ellagawa (Kalu Ganga) | 5.21 | 🟢 Normal | -0.028 |  |
| 2026-12-01 15:03:45 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.45 | 🟢 Normal | -0.029 |  |
| 2026-12-01 15:02:55 | Magura (Kalu Ganga) | 1.99 | 🟢 Normal | -0.034 |  |
| 2026-12-01 15:08:48 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | -0.049 |  |
| 2026-12-01 15:05:49 | Glencourse (Kelani Ganga) | 9.85 | 🟢 Normal | -0.049 |  |
| 2026-12-01 15:05:04 | Peradeniya (Mahaweli Ganga) | 2.43 | 🟢 Normal | -0.069 |  |

## River Water Level Charts by Station

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)