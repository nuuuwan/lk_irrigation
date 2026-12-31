# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--31_13:29:12-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **357,548 measurements** from **39** stations.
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
| 2026-12-31 13:29:12 | Urawa (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:22:57 | Urawa (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:19:58 | Nagalagam Street (Kelani Ganga) | 0.15 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:15:54 | Norwood (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:15:52 | Norwood (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:15:50 | Norwood (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:15:46 | Moragaswewa (Deduru Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:15:21 | Magura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.057 |  |
| 2026-12-31 13:14:31 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:14:18 | Peradeniya (Mahaweli Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:14:16 | Peradeniya (Mahaweli Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:13:42 | Dunamale (Aththanagalu Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:07:40 | Manampitiya (Mahaweli Ganga) | 2.83 | 🟢 Normal | -0.047 |  |
| 2026-12-31 13:06:49 | Thanamalwila (Kirindi Oya) | 1.61 | 🟢 Normal | -0.009 |  |
| 2026-12-31 13:06:43 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:06:34 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | -0.039 |  |
| 2026-12-31 13:06:27 | Hanwella (Kelani Ganga) | 0.95 | 🟢 Normal | -0.047 |  |
| 2026-12-31 13:06:08 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:05:45 | Putupaula (Kalu Ganga) | 0.52 | 🟢 Normal | -0.062 |  |
| 2026-12-31 13:05:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.90 | 🟢 Normal | -0.049 |  |
| 2026-12-31 13:05:31 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | -0.009 |  |
| 2026-12-31 13:05:05 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:04:42 | Padiyathalawa (Maduru Oya) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-12-31 13:04:35 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-31 13:03:58 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:03:28 | Badalgama (Maha Oya) | 2.30 | 🟢 Normal | -0.010 |  |
| 2026-12-31 13:03:04 | Thalgahagoda (Nilwala Ganga) | 0.42 | 🟢 Normal | -0.046 |  |
| 2026-12-31 13:02:58 | Rathnapura (Kalu Ganga) | 1.56 | 🟢 Normal | -0.054 |  |
| 2026-12-31 13:02:54 | Giriulla (Maha Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:02:49 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:02:19 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | 0.151 | 🔺 Rising |
| 2026-12-31 13:02:07 | Thaldena (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:02:03 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | -0.020 |  |
| 2026-12-31 13:01:51 | Horowpothana (Yan Oya) | 2.66 | 🟢 Normal | -0.062 |  |
| 2026-12-31 13:01:36 | Moraketiya (Walawe Ganga) | 1.83 | 🟢 Normal | -0.020 |  |
| 2026-12-31 13:01:20 | Ellagawa (Kalu Ganga) | 5.26 | 🟢 Normal | -0.072 |  |
| 2026-12-31 13:01:15 | Panadugama (Nilwala Ganga) | 3.22 | 🟢 Normal | -0.017 |  |
| 2026-12-31 13:01:02 | Thanthirimale (Malwathu Oya) | 1.39 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 13:02:19 | Kithulgala (Kelani Ganga) | 1.60 | 🟢 Normal | 0.151 | 🔺 Rising |
| 2026-12-31 13:04:35 | Deraniyagala (Kelani Ganga) | 0.50 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-31 12:06:08 | Wellawaya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:15:46 | Moragaswewa (Deduru Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:14:31 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:02:54 | Giriulla (Maha Oya) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:02:49 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:06:43 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:15:54 | Norwood (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-31 12:05:08 | Baddegama (Gin Ganga) | 2.18 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:19:58 | Nagalagam Street (Kelani Ganga) | 0.15 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:03:58 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:13:42 | Dunamale (Aththanagalu Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:02:07 | Thaldena (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:05:05 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:06:08 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:01:02 | Thanthirimale (Malwathu Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:14:18 | Peradeniya (Mahaweli Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:29:12 | Urawa (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-31 13:06:49 | Thanamalwila (Kirindi Oya) | 1.61 | 🟢 Normal | -0.009 |  |
| 2026-12-31 13:05:31 | Kuda Oya (Kirindi Oya) | 1.63 | 🟢 Normal | -0.009 |  |
| 2026-12-31 13:03:28 | Badalgama (Maha Oya) | 2.30 | 🟢 Normal | -0.010 |  |
| 2026-12-31 12:02:55 | Nakkala (Kumbukkan Oya) | 1.58 | 🟢 Normal | -0.010 |  |
| 2026-12-31 13:04:42 | Padiyathalawa (Maduru Oya) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-12-31 13:01:15 | Panadugama (Nilwala Ganga) | 3.22 | 🟢 Normal | -0.017 |  |
| 2026-12-31 12:02:15 | Siyambalanduwa (Heda Oya) | 1.50 | 🟢 Normal | -0.019 |  |
| 2026-12-31 13:01:36 | Moraketiya (Walawe Ganga) | 1.83 | 🟢 Normal | -0.020 |  |
| 2026-12-31 13:02:03 | Nawalapitiya (Mahaweli Ganga) | 0.99 | 🟢 Normal | -0.020 |  |
| 2026-12-31 13:06:34 | Thawalama (Gin Ganga) | 1.60 | 🟢 Normal | -0.039 |  |
| 2026-12-31 13:03:04 | Thalgahagoda (Nilwala Ganga) | 0.42 | 🟢 Normal | -0.046 |  |
| 2026-12-31 13:06:27 | Hanwella (Kelani Ganga) | 0.95 | 🟢 Normal | -0.047 |  |
| 2026-12-31 13:07:40 | Manampitiya (Mahaweli Ganga) | 2.83 | 🟢 Normal | -0.047 |  |
| 2026-12-31 13:05:35 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.90 | 🟢 Normal | -0.049 |  |
| 2026-12-31 12:01:15 | Weraganthota (Mahaweli Ganga) | -0.51 | 🟢 Normal | -0.050 |  |
| 2026-12-31 13:02:58 | Rathnapura (Kalu Ganga) | 1.56 | 🟢 Normal | -0.054 |  |
| 2026-12-31 13:15:21 | Magura (Kalu Ganga) | 1.67 | 🟢 Normal | -0.057 |  |
| 2026-12-31 13:05:45 | Putupaula (Kalu Ganga) | 0.52 | 🟢 Normal | -0.062 |  |
| 2026-12-31 13:01:51 | Horowpothana (Yan Oya) | 2.66 | 🟢 Normal | -0.062 |  |
| 2026-12-31 13:01:20 | Ellagawa (Kalu Ganga) | 5.26 | 🟢 Normal | -0.072 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)