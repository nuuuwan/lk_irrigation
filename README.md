# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--20_18:03:30-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **347,880 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **28** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 18:03:30 | Urawa (Nilwala Ganga) | 0.96 | 🟢 Normal | -0.011 |  |
| 2026-12-20 18:03:24 | Badalgama (Maha Oya) | 2.59 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:03:12 | Katharagama (Menik Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:03:09 | Peradeniya (Mahaweli Ganga) | 1.95 | 🟢 Normal | -0.211 |  |
| 2026-12-20 18:03:08 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:03:03 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:02:55 | Rathnapura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-20 18:02:40 | Deraniyagala (Kelani Ganga) | 0.56 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-20 18:02:37 | Magura (Kalu Ganga) | 1.28 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-20 18:02:30 | Thawalama (Gin Ganga) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:02:20 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:02:16 | Hanwella (Kelani Ganga) | 1.27 | 🟢 Normal | -0.010 |  |
| 2026-12-20 18:02:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.05 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-20 18:02:15 | Ellagawa (Kalu Ganga) | 4.70 | 🟢 Normal | -0.010 |  |
| 2026-12-20 18:02:14 | Pitabeddara (Nilwala Ganga) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-20 18:02:11 | Holombuwa (Kelani Ganga) | 0.57 | 🟢 Normal | -0.010 |  |
| 2026-12-20 18:02:10 | Weraganthota (Mahaweli Ganga) | -1.30 | 🟢 Normal | -0.040 |  |
| 2026-12-20 18:02:09 | Thanthirimale (Malwathu Oya) | 1.88 | 🟢 Normal | -0.021 |  |
| 2026-12-20 18:02:01 | Padiyathalawa (Maduru Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:01:40 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:01:23 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:01:21 | Moragaswewa (Deduru Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:01:19 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:01:12 | Giriulla (Maha Oya) | 1.34 | 🟢 Normal | -0.012 |  |
| 2026-12-20 18:01:06 | Putupaula (Kalu Ganga) | 0.32 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-20 18:01:00 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | -0.012 |  |
| 2026-12-20 18:00:35 | Siyambalanduwa (Heda Oya) | 0.96 | 🟢 Normal | -0.010 |  |
| 2026-12-20 17:23:17 | Dunamale (Aththanagalu Oya) | 1.12 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 17:07:13 | Kithulgala (Kelani Ganga) | 1.93 | 🟢 Normal | 0.417 | 🔺 Rising |
| 2026-12-20 18:02:55 | Rathnapura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-20 18:02:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.05 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-20 18:02:40 | Deraniyagala (Kelani Ganga) | 0.56 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-20 18:01:06 | Putupaula (Kalu Ganga) | 0.32 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-20 18:02:37 | Magura (Kalu Ganga) | 1.28 | 🟢 Normal | 0.012 | 🔺 Rising |
| 2026-12-20 18:01:40 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:01:21 | Moragaswewa (Deduru Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:02:20 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:01:23 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:13:34 | Horowpothana (Yan Oya) | 2.21 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:00:59 | Galgamuwa (Mee Oya) | 0.39 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:13:46 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:13:52 | Baddegama (Gin Ganga) | 1.23 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:02:01 | Padiyathalawa (Maduru Oya) | 1.04 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:08:22 | Nagalagam Street (Kelani Ganga) | 0.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:03:03 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:23:17 | Dunamale (Aththanagalu Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:03:12 | Katharagama (Menik Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:03:24 | Badalgama (Maha Oya) | 2.59 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:02:30 | Thawalama (Gin Ganga) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:03:08 | Kuda Oya (Kirindi Oya) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-20 18:01:19 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-20 17:03:16 | Manampitiya (Mahaweli Ganga) | 2.43 | 🟢 Normal | -0.010 |  |
| 2026-12-20 18:00:35 | Siyambalanduwa (Heda Oya) | 0.96 | 🟢 Normal | -0.010 |  |
| 2026-12-20 18:02:16 | Hanwella (Kelani Ganga) | 1.27 | 🟢 Normal | -0.010 |  |
| 2026-12-20 18:02:11 | Holombuwa (Kelani Ganga) | 0.57 | 🟢 Normal | -0.010 |  |
| 2026-12-20 18:02:14 | Pitabeddara (Nilwala Ganga) | 1.22 | 🟢 Normal | -0.010 |  |
| 2026-12-20 18:02:15 | Ellagawa (Kalu Ganga) | 4.70 | 🟢 Normal | -0.010 |  |
| 2026-12-20 18:03:30 | Urawa (Nilwala Ganga) | 0.96 | 🟢 Normal | -0.011 |  |
| 2026-12-20 18:01:12 | Giriulla (Maha Oya) | 1.34 | 🟢 Normal | -0.012 |  |
| 2026-12-20 18:01:00 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | -0.012 |  |
| 2026-12-20 17:05:34 | Thaldena (Mahaweli Ganga) | 0.91 | 🟢 Normal | -0.020 |  |
| 2026-12-20 18:02:09 | Thanthirimale (Malwathu Oya) | 1.88 | 🟢 Normal | -0.021 |  |
| 2026-12-20 17:07:38 | Thalgahagoda (Nilwala Ganga) | 0.76 | 🟢 Normal | -0.031 |  |
| 2026-12-20 17:02:22 | Panadugama (Nilwala Ganga) | 3.60 | 🟢 Normal | -0.035 |  |
| 2026-12-20 18:02:10 | Weraganthota (Mahaweli Ganga) | -1.30 | 🟢 Normal | -0.040 |  |
| 2026-12-20 17:07:48 | Glencourse (Kelani Ganga) | 9.42 | 🟢 Normal | -0.071 |  |
| 2026-12-20 18:03:09 | Peradeniya (Mahaweli Ganga) | 1.95 | 🟢 Normal | -0.211 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)