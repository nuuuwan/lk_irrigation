# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--31_19:03:04-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **357,763 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **16** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 19:03:04 | Kithulgala (Kelani Ganga) | 2.02 | 🟢 Normal | 0.386 | 🔺 Rising |
| 2026-12-31 19:02:49 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-31 19:02:45 | Nakkala (Kumbukkan Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-31 19:02:44 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-31 19:02:42 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | -0.012 |  |
| 2026-12-31 19:02:42 | Dunamale (Aththanagalu Oya) | 1.42 | 🟢 Normal | 0.280 | 🔺 Rising |
| 2026-12-31 19:02:24 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-31 19:02:21 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-31 19:01:53 | Siyambalanduwa (Heda Oya) | 1.42 | 🟢 Normal | -0.031 |  |
| 2026-12-31 19:01:36 | Panadugama (Nilwala Ganga) | 3.08 | 🟢 Normal | -0.036 |  |
| 2026-12-31 19:01:26 | Ellagawa (Kalu Ganga) | 4.99 | 🟢 Normal | -0.010 |  |
| 2026-12-31 19:01:24 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-31 19:01:18 | Manampitiya (Mahaweli Ganga) | 2.61 | 🟢 Normal | -0.024 |  |
| 2026-12-31 19:00:31 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:32:22 | Thalgahagoda (Nilwala Ganga) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:14:48 | Padiyathalawa (Maduru Oya) | 1.38 | 🟢 Normal | -0.016 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 19:03:04 | Kithulgala (Kelani Ganga) | 2.02 | 🟢 Normal | 0.386 | 🔺 Rising |
| 2026-12-31 19:02:42 | Dunamale (Aththanagalu Oya) | 1.42 | 🟢 Normal | 0.280 | 🔺 Rising |
| 2026-12-31 18:06:38 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.057 | 🔺 Rising |
| 2026-12-31 18:01:47 | Putupaula (Kalu Ganga) | 0.61 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-31 18:03:08 | Rathnapura (Kalu Ganga) | 1.44 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-31 18:01:09 | Nawalapitiya (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-31 18:03:49 | Thaldena (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-31 19:00:31 | Wellawaya (Kirindi Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-31 19:02:45 | Nakkala (Kumbukkan Oya) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:10:54 | Moragaswewa (Deduru Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-31 19:02:44 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:01:51 | Giriulla (Maha Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:18 | Galgamuwa (Mee Oya) | 0.36 | 🟢 Normal | 0.000 |  |
| 2026-12-31 19:02:49 | Norwood (Kelani Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:03:11 | Hanwella (Kelani Ganga) | 0.86 | 🟢 Normal | 0.000 |  |
| 2026-12-31 19:02:21 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-31 19:02:24 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:18 | Badalgama (Maha Oya) | 2.27 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:04:24 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:18 | Thanthirimale (Malwathu Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:02:21 | Thawalama (Gin Ganga) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:08:11 | Urawa (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-31 18:32:22 | Thalgahagoda (Nilwala Ganga) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-31 19:01:24 | Kuda Oya (Kirindi Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-12-31 17:05:35 | Thanamalwila (Kirindi Oya) | 1.56 | 🟢 Normal | -0.009 |  |
| 2026-12-31 19:01:26 | Ellagawa (Kalu Ganga) | 4.99 | 🟢 Normal | -0.010 |  |
| 2026-12-31 19:02:42 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | -0.012 |  |
| 2026-12-31 18:14:48 | Padiyathalawa (Maduru Oya) | 1.38 | 🟢 Normal | -0.016 |  |
| 2026-12-31 18:08:21 | Katharagama (Menik Ganga) | 0.36 | 🟢 Normal | -0.019 |  |
| 2026-12-31 18:00:54 | Pitabeddara (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.020 |  |
| 2026-12-31 18:06:20 | Baddegama (Gin Ganga) | 1.97 | 🟢 Normal | -0.022 |  |
| 2026-12-31 19:01:18 | Manampitiya (Mahaweli Ganga) | 2.61 | 🟢 Normal | -0.024 |  |
| 2026-12-31 19:01:53 | Siyambalanduwa (Heda Oya) | 1.42 | 🟢 Normal | -0.031 |  |
| 2026-12-31 19:01:36 | Panadugama (Nilwala Ganga) | 3.08 | 🟢 Normal | -0.036 |  |
| 2026-12-31 18:03:02 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.45 | 🟢 Normal | -0.050 |  |
| 2026-12-31 18:04:34 | Horowpothana (Yan Oya) | 2.43 | 🟢 Normal | -0.067 |  |
| 2026-12-31 18:02:23 | Peradeniya (Mahaweli Ganga) | 1.60 | 🟢 Normal | -0.101 |  |
| 2026-12-31 18:06:21 | Glencourse (Kelani Ganga) | 9.00 | 🟢 Normal | -0.136 |  |
| 2026-12-31 18:00:51 | Weraganthota (Mahaweli Ganga) | -0.61 | 🟢 Normal | -7.875 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)