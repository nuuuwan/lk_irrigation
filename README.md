# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--17_11:03:01-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **344,902 measurements** from **39** stations.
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
| 2026-12-17 11:03:01 | Baddegama (Gin Ganga) | 1.55 | 🟢 Normal | -0.110 |  |
| 2026-12-17 11:02:56 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | -0.010 |  |
| 2026-12-17 11:02:56 | Thawalama (Gin Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-17 11:02:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.71 | 🟢 Normal | 0.000 |  |
| 2026-12-17 11:02:44 | Wellawaya (Kirindi Oya) | 1.07 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-17 11:02:34 | Hanwella (Kelani Ganga) | 1.89 | 🟢 Normal | -0.010 |  |
| 2026-12-17 11:02:26 | Thanthirimale (Malwathu Oya) | 2.13 | 🟢 Normal | -0.020 |  |
| 2026-12-17 11:02:13 | Glencourse (Kelani Ganga) | 10.16 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-17 11:02:08 | Deraniyagala (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-17 11:02:06 | Padiyathalawa (Maduru Oya) | 0.99 | 🟢 Normal | -0.013 |  |
| 2026-12-17 11:01:38 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-17 11:01:37 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-17 11:01:35 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 11:01:13 | Weraganthota (Mahaweli Ganga) | -1.39 | 🟢 Normal | -0.080 |  |
| 2026-12-17 11:01:10 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-17 11:00:56 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-17 11:00:28 | Nakkala (Kumbukkan Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-17 11:00:22 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-17 11:00:16 | Moragaswewa (Deduru Oya) | 1.58 | 🟢 Normal | -0.031 |  |
| 2026-12-17 10:29:52 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | -0.014 |  |
| 2026-12-17 10:19:09 | Thalgahagoda (Nilwala Ganga) | 0.71 | 🟢 Normal | -0.008 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 10:03:45 | Kithulgala (Kelani Ganga) | 1.71 | 🟢 Normal | 0.102 | 🔺 Rising |
| 2026-12-17 11:01:37 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-17 11:02:13 | Glencourse (Kelani Ganga) | 10.16 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-17 10:03:02 | Galgamuwa (Mee Oya) | 1.00 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-17 11:02:44 | Wellawaya (Kirindi Oya) | 1.07 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-17 10:06:07 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-17 11:00:28 | Nakkala (Kumbukkan Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-17 11:01:38 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-17 11:01:35 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:03:07 | Giriulla (Maha Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:01:25 | Magura (Kalu Ganga) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-17 11:02:08 | Deraniyagala (Kelani Ganga) | 0.76 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:01:33 | Ellagawa (Kalu Ganga) | 5.30 | 🟢 Normal | 0.000 |  |
| 2026-12-17 11:00:22 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:01:31 | Siyambalanduwa (Heda Oya) | 0.93 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:03:16 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:04:44 | Holombuwa (Kelani Ganga) | 0.69 | 🟢 Normal | 0.000 |  |
| 2026-12-17 11:02:56 | Thawalama (Gin Ganga) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-17 11:00:56 | Kuda Oya (Kirindi Oya) | 1.52 | 🟢 Normal | 0.000 |  |
| 2026-12-17 11:01:10 | Thanamalwila (Kirindi Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-17 11:02:46 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.71 | 🟢 Normal | 0.000 |  |
| 2026-12-17 10:19:09 | Thalgahagoda (Nilwala Ganga) | 0.71 | 🟢 Normal | -0.008 |  |
| 2026-12-17 10:13:40 | Urawa (Nilwala Ganga) | 0.96 | 🟢 Normal | -0.010 |  |
| 2026-12-17 10:02:04 | Manampitiya (Mahaweli Ganga) | 2.81 | 🟢 Normal | -0.010 |  |
| 2026-12-17 11:02:56 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | -0.010 |  |
| 2026-12-17 11:02:34 | Hanwella (Kelani Ganga) | 1.89 | 🟢 Normal | -0.010 |  |
| 2026-12-17 10:05:34 | Badalgama (Maha Oya) | 2.82 | 🟢 Normal | -0.010 |  |
| 2026-12-17 10:03:25 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | -0.010 |  |
| 2026-12-17 10:04:01 | Rathnapura (Kalu Ganga) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-17 11:02:06 | Padiyathalawa (Maduru Oya) | 0.99 | 🟢 Normal | -0.013 |  |
| 2026-12-17 10:29:52 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | -0.014 |  |
| 2026-12-17 10:04:00 | Dunamale (Aththanagalu Oya) | 2.01 | 🟢 Normal | -0.019 |  |
| 2026-12-17 11:02:26 | Thanthirimale (Malwathu Oya) | 2.13 | 🟢 Normal | -0.020 |  |
| 2026-12-17 10:08:55 | Panadugama (Nilwala Ganga) | 3.48 | 🟢 Normal | -0.020 |  |
| 2026-12-17 11:00:16 | Moragaswewa (Deduru Oya) | 1.58 | 🟢 Normal | -0.031 |  |
| 2026-12-17 11:01:13 | Weraganthota (Mahaweli Ganga) | -1.39 | 🟢 Normal | -0.080 |  |
| 2026-12-17 10:02:46 | Nagalagam Street (Kelani Ganga) | 0.37 | 🟢 Normal | -0.097 |  |
| 2026-12-17 10:05:02 | Peradeniya (Mahaweli Ganga) | 2.90 | 🟢 Normal | -0.103 |  |
| 2026-12-17 11:03:01 | Baddegama (Gin Ganga) | 1.55 | 🟢 Normal | -0.110 |  |

## River Water Level Charts by Station

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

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

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)