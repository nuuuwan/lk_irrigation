# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--01_17:06:08-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **330,820 measurements** from **39** stations.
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
| 2026-12-01 17:06:08 | Rathnapura (Kalu Ganga) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-01 17:05:53 | Dunamale (Aththanagalu Oya) | 1.89 | 🟢 Normal | -0.019 |  |
| 2026-12-01 17:05:50 | Thaldena (Mahaweli Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-01 17:05:46 | Thalgahagoda (Nilwala Ganga) | 1.23 | 🟢 Normal | -0.014 |  |
| 2026-12-01 17:05:39 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-01 17:05:26 | Moragaswewa (Deduru Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-01 17:05:19 | Baddegama (Gin Ganga) | 1.65 | 🟢 Normal | -0.047 |  |
| 2026-12-01 17:05:08 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-01 17:04:48 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | -0.011 |  |
| 2026-12-01 17:04:09 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-01 17:04:03 | Galgamuwa (Mee Oya) | 0.14 | 🟢 Normal | 0.000 |  |
| 2026-12-01 17:03:53 | Wellawaya (Kirindi Oya) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-01 17:03:52 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-01 17:03:43 | Thanamalwila (Kirindi Oya) | 1.52 | 🟢 Normal | 0.236 | 🔺 Rising |
| 2026-12-01 17:02:59 | Nakkala (Kumbukkan Oya) | 0.84 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-01 17:02:55 | Giriulla (Maha Oya) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-01 17:02:52 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | -0.010 |  |
| 2026-12-01 17:02:33 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.38 | 🟢 Normal | -0.040 |  |
| 2026-12-01 17:02:26 | Ellagawa (Kalu Ganga) | 5.18 | 🟢 Normal | -0.020 |  |
| 2026-12-01 17:01:53 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-01 17:01:52 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-01 17:01:24 | Thanthirimale (Malwathu Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-01 17:00:54 | Horowpothana (Yan Oya) | 1.89 | 🟢 Normal | -0.010 |  |
| 2026-12-01 17:00:36 | Siyambalanduwa (Heda Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-01 17:00:32 | Manampitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-01 17:00:31 | Pitabeddara (Nilwala Ganga) | 1.29 | 🟢 Normal | -0.020 |  |
| 2026-12-01 16:38:17 | Panadugama (Nilwala Ganga) | 4.51 | 🟢 Normal | -0.026 |  |
| 2026-12-01 16:21:22 | Thalgahagoda (Nilwala Ganga) | 1.24 | 🟢 Normal | -0.014 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-01 17:03:43 | Thanamalwila (Kirindi Oya) | 1.52 | 🟢 Normal | 0.236 | 🔺 Rising |
| 2026-12-01 17:04:09 | Kithulgala (Kelani Ganga) | 1.82 | 🟢 Normal | 0.062 | 🔺 Rising |
| 2026-12-01 17:02:59 | Nakkala (Kumbukkan Oya) | 0.84 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-01 17:03:52 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-01 17:00:32 | Manampitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-01 16:04:50 | Yaka Wewa (Ma Oya) | 0.49 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-01 17:01:53 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-12-01 17:05:26 | Moragaswewa (Deduru Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:02:03 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-01 17:04:03 | Galgamuwa (Mee Oya) | 0.14 | 🟢 Normal | 0.000 |  |
| 2026-12-01 17:01:52 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:02:43 | Hanwella (Kelani Ganga) | 1.65 | 🟢 Normal | 0.000 |  |
| 2026-12-01 15:03:28 | Padiyathalawa (Maduru Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-01 17:05:08 | Moraketiya (Walawe Ganga) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-01 17:00:36 | Siyambalanduwa (Heda Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-01 17:05:50 | Thaldena (Mahaweli Ganga) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-01 17:05:39 | Katharagama (Menik Ganga) | 0.53 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:06:53 | Badalgama (Maha Oya) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-01 17:06:08 | Rathnapura (Kalu Ganga) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-01 17:01:24 | Thanthirimale (Malwathu Oya) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:09:42 | Thawalama (Gin Ganga) | 1.78 | 🟢 Normal | 0.000 |  |
| 2026-12-01 16:06:26 | Urawa (Nilwala Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-01 17:03:53 | Wellawaya (Kirindi Oya) | 1.18 | 🟢 Normal | -0.010 |  |
| 2026-12-01 17:02:55 | Giriulla (Maha Oya) | 1.40 | 🟢 Normal | -0.010 |  |
| 2026-12-01 16:04:22 | Holombuwa (Kelani Ganga) | 0.70 | 🟢 Normal | -0.010 |  |
| 2026-12-01 17:00:54 | Horowpothana (Yan Oya) | 1.89 | 🟢 Normal | -0.010 |  |
| 2026-12-01 17:02:52 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | -0.010 |  |
| 2026-12-01 17:04:48 | Peradeniya (Mahaweli Ganga) | 2.40 | 🟢 Normal | -0.011 |  |
| 2026-12-01 17:05:46 | Thalgahagoda (Nilwala Ganga) | 1.23 | 🟢 Normal | -0.014 |  |
| 2026-12-01 16:05:45 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | -0.019 |  |
| 2026-12-01 17:05:53 | Dunamale (Aththanagalu Oya) | 1.89 | 🟢 Normal | -0.019 |  |
| 2026-12-01 16:04:04 | Magura (Kalu Ganga) | 1.97 | 🟢 Normal | -0.020 |  |
| 2026-12-01 16:03:38 | Putupaula (Kalu Ganga) | 0.70 | 🟢 Normal | -0.020 |  |
| 2026-12-01 17:02:26 | Ellagawa (Kalu Ganga) | 5.18 | 🟢 Normal | -0.020 |  |
| 2026-12-01 17:00:31 | Pitabeddara (Nilwala Ganga) | 1.29 | 🟢 Normal | -0.020 |  |
| 2026-12-01 16:38:17 | Panadugama (Nilwala Ganga) | 4.51 | 🟢 Normal | -0.026 |  |
| 2026-12-01 17:02:33 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.38 | 🟢 Normal | -0.040 |  |
| 2026-12-01 17:05:19 | Baddegama (Gin Ganga) | 1.65 | 🟢 Normal | -0.047 |  |
| 2026-12-01 16:03:30 | Glencourse (Kelani Ganga) | 9.78 | 🟢 Normal | -0.073 |  |

## River Water Level Charts by Station

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)