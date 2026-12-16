# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--16_16:03:21-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **344,210 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **21** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 16:03:21 | Nakkala (Kumbukkan Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-16 16:03:17 | Hanwella (Kelani Ganga) | 2.41 | 🟢 Normal | -0.070 |  |
| 2026-12-16 16:03:09 | Moragaswewa (Deduru Oya) | 2.30 | 🟢 Normal | -0.021 |  |
| 2026-12-16 16:03:06 | Wellawaya (Kirindi Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:03:03 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:03:02 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:02:55 | Magura (Kalu Ganga) | 0.81 | 🟢 Normal | -0.923 |  |
| 2026-12-16 16:02:51 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:02:51 | Glencourse (Kelani Ganga) | 10.35 | 🟢 Normal | -0.051 |  |
| 2026-12-16 16:02:40 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-16 16:02:27 | Thanthirimale (Malwathu Oya) | 2.21 | 🟢 Normal | -0.010 |  |
| 2026-12-16 16:02:21 | Baddegama (Gin Ganga) | 2.07 | 🟢 Normal | -0.052 |  |
| 2026-12-16 16:02:18 | Peradeniya (Mahaweli Ganga) | 3.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 16:02:17 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:02:15 | Panadugama (Nilwala Ganga) | 4.09 | 🟢 Normal | -0.063 |  |
| 2026-12-16 16:02:06 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-16 16:01:36 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | -0.111 |  |
| 2026-12-16 16:01:33 | Ellagawa (Kalu Ganga) | 6.00 | 🟢 Normal | -0.108 |  |
| 2026-12-16 16:01:31 | Manampitiya (Mahaweli Ganga) | 2.86 | 🟢 Normal | -0.020 |  |
| 2026-12-16 16:01:09 | Weraganthota (Mahaweli Ganga) | -0.55 | 🟢 Normal | 0.148 | 🔺 Rising |
| 2026-12-16 16:00:09 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-16 16:01:09 | Weraganthota (Mahaweli Ganga) | -0.55 | 🟢 Normal | 0.148 | 🔺 Rising |
| 2026-12-16 16:02:06 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.100 | 🔺 Rising |
| 2026-12-16 15:04:50 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-16 16:02:18 | Peradeniya (Mahaweli Ganga) | 3.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-16 16:03:06 | Wellawaya (Kirindi Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-16 15:01:30 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:02:17 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-16 15:01:03 | Horowpothana (Yan Oya) | 2.28 | 🟢 Normal | 0.000 |  |
| 2026-12-16 15:04:31 | Galgamuwa (Mee Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:03:03 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-16 15:03:03 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:02:51 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | 0.000 |  |
| 2026-12-16 15:05:44 | Urawa (Nilwala Ganga) | 1.11 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:03:02 | Thalgahagoda (Nilwala Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-16 16:03:21 | Nakkala (Kumbukkan Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-16 15:03:27 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | -0.010 |  |
| 2026-12-16 16:00:09 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-16 15:02:34 | Thawalama (Gin Ganga) | 1.77 | 🟢 Normal | -0.010 |  |
| 2026-12-16 16:02:27 | Thanthirimale (Malwathu Oya) | 2.21 | 🟢 Normal | -0.010 |  |
| 2026-12-16 16:02:40 | Padiyathalawa (Maduru Oya) | 1.10 | 🟢 Normal | -0.010 |  |
| 2026-12-16 15:03:43 | Thaldena (Mahaweli Ganga) | 0.80 | 🟢 Normal | -0.011 |  |
| 2026-12-16 15:07:26 | Pitabeddara (Nilwala Ganga) | 1.07 | 🟢 Normal | -0.011 |  |
| 2026-12-16 15:05:31 | Holombuwa (Kelani Ganga) | 0.77 | 🟢 Normal | -0.019 |  |
| 2026-12-16 15:13:49 | Dunamale (Aththanagalu Oya) | 2.32 | 🟢 Normal | -0.020 |  |
| 2026-12-16 16:01:31 | Manampitiya (Mahaweli Ganga) | 2.86 | 🟢 Normal | -0.020 |  |
| 2026-12-16 15:03:51 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | -0.020 |  |
| 2026-12-16 15:04:25 | Badalgama (Maha Oya) | 3.05 | 🟢 Normal | -0.021 |  |
| 2026-12-16 16:03:09 | Moragaswewa (Deduru Oya) | 2.30 | 🟢 Normal | -0.021 |  |
| 2026-12-16 15:06:15 | Rathnapura (Kalu Ganga) | 1.90 | 🟢 Normal | -0.023 |  |
| 2026-12-16 15:04:38 | Giriulla (Maha Oya) | 1.79 | 🟢 Normal | -0.034 |  |
| 2026-12-16 15:03:16 | Putupaula (Kalu Ganga) | 1.09 | 🟢 Normal | -0.041 |  |
| 2026-12-16 16:02:51 | Glencourse (Kelani Ganga) | 10.35 | 🟢 Normal | -0.051 |  |
| 2026-12-16 16:02:21 | Baddegama (Gin Ganga) | 2.07 | 🟢 Normal | -0.052 |  |
| 2026-12-16 16:02:15 | Panadugama (Nilwala Ganga) | 4.09 | 🟢 Normal | -0.063 |  |
| 2026-12-16 16:03:17 | Hanwella (Kelani Ganga) | 2.41 | 🟢 Normal | -0.070 |  |
| 2026-12-16 15:06:34 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.71 | 🟢 Normal | -0.075 |  |
| 2026-12-16 16:01:33 | Ellagawa (Kalu Ganga) | 6.00 | 🟢 Normal | -0.108 |  |
| 2026-12-16 16:01:36 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | -0.111 |  |
| 2026-12-16 16:02:55 | Magura (Kalu Ganga) | 0.81 | 🟢 Normal | -0.923 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)