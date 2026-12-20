# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--20_15:03:15-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **347,760 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **24** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 15:03:15 | Weraganthota (Mahaweli Ganga) | -1.20 | 🟢 Normal | -0.080 |  |
| 2026-12-20 15:03:05 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-20 15:03:04 | Rathnapura (Kalu Ganga) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-20 15:03:00 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-20 15:02:46 | Hanwella (Kelani Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-20 15:02:40 | Urawa (Nilwala Ganga) | 0.99 | 🟢 Normal | -0.021 |  |
| 2026-12-20 15:02:40 | Giriulla (Maha Oya) | 1.37 | 🟢 Normal | -0.012 |  |
| 2026-12-20 15:02:36 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 15:02:26 | Manampitiya (Mahaweli Ganga) | 2.45 | 🟢 Normal | -0.021 |  |
| 2026-12-20 15:02:21 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-20 15:02:15 | Peradeniya (Mahaweli Ganga) | 2.20 | 🟢 Normal | -0.069 |  |
| 2026-12-20 15:02:12 | Thanthirimale (Malwathu Oya) | 1.92 | 🟢 Normal | 0.000 |  |
| 2026-12-20 15:01:50 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-20 15:01:36 | Thawalama (Gin Ganga) | 1.50 | 🟢 Normal | -0.062 |  |
| 2026-12-20 15:01:32 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 15:01:30 | Nakkala (Kumbukkan Oya) | 1.26 | 🟢 Normal | -0.020 |  |
| 2026-12-20 15:01:25 | Pitabeddara (Nilwala Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 15:01:21 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-20 15:01:20 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 15:01:10 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | -0.010 |  |
| 2026-12-20 15:00:24 | Padiyathalawa (Maduru Oya) | 1.00 | 🟢 Normal | -0.011 |  |
| 2026-12-20 14:28:29 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 14:15:43 | Magura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-20 14:13:03 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 14:05:31 | Glencourse (Kelani Ganga) | 9.59 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-20 14:01:27 | Kithulgala (Kelani Ganga) | 1.47 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-20 15:01:32 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 15:01:50 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-20 14:06:53 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-20 15:01:20 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 15:02:21 | Horowpothana (Yan Oya) | 2.20 | 🟢 Normal | 0.000 |  |
| 2026-12-20 15:03:00 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-20 14:15:43 | Magura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-20 15:01:25 | Pitabeddara (Nilwala Ganga) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 14:13:03 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-20 15:02:46 | Hanwella (Kelani Ganga) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-20 14:01:30 | Ellagawa (Kalu Ganga) | 4.71 | 🟢 Normal | 0.000 |  |
| 2026-12-20 14:09:21 | Baddegama (Gin Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-20 14:07:23 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 15:01:21 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-20 15:02:36 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 14:06:11 | Holombuwa (Kelani Ganga) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 15:02:12 | Thanthirimale (Malwathu Oya) | 1.92 | 🟢 Normal | 0.000 |  |
| 2026-12-20 14:00:48 | Thalgahagoda (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 15:03:05 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-20 14:10:16 | Dunamale (Aththanagalu Oya) | 1.14 | 🟢 Normal | -0.009 |  |
| 2026-12-20 14:07:40 | Katharagama (Menik Ganga) | 0.51 | 🟢 Normal | -0.009 |  |
| 2026-12-20 15:01:10 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | -0.010 |  |
| 2026-12-20 15:03:04 | Rathnapura (Kalu Ganga) | 1.14 | 🟢 Normal | -0.010 |  |
| 2026-12-20 15:00:24 | Padiyathalawa (Maduru Oya) | 1.00 | 🟢 Normal | -0.011 |  |
| 2026-12-20 15:02:40 | Giriulla (Maha Oya) | 1.37 | 🟢 Normal | -0.012 |  |
| 2026-12-20 14:08:03 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.85 | 🟢 Normal | -0.012 |  |
| 2026-12-20 14:03:38 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | -0.020 |  |
| 2026-12-20 15:01:30 | Nakkala (Kumbukkan Oya) | 1.26 | 🟢 Normal | -0.020 |  |
| 2026-12-20 14:05:27 | Thaldena (Mahaweli Ganga) | 0.96 | 🟢 Normal | -0.020 |  |
| 2026-12-20 15:02:40 | Urawa (Nilwala Ganga) | 0.99 | 🟢 Normal | -0.021 |  |
| 2026-12-20 15:02:26 | Manampitiya (Mahaweli Ganga) | 2.45 | 🟢 Normal | -0.021 |  |
| 2026-12-20 14:06:45 | Panadugama (Nilwala Ganga) | 3.68 | 🟢 Normal | -0.025 |  |
| 2026-12-20 14:08:34 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | -0.029 |  |
| 2026-12-20 14:03:20 | Putupaula (Kalu Ganga) | 0.45 | 🟢 Normal | -0.040 |  |
| 2026-12-20 15:01:36 | Thawalama (Gin Ganga) | 1.50 | 🟢 Normal | -0.062 |  |
| 2026-12-20 15:02:15 | Peradeniya (Mahaweli Ganga) | 2.20 | 🟢 Normal | -0.069 |  |
| 2026-12-20 15:03:15 | Weraganthota (Mahaweli Ganga) | -1.20 | 🟢 Normal | -0.080 |  |

## River Water Level Charts by Station

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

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

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)