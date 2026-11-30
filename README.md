# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--30_14:15:49-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **329,824 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 14:15:49 | Magura (Kalu Ganga) | 1.98 | 🟢 Normal | -0.018 |  |
| 2026-11-30 14:13:40 | Baddegama (Gin Ganga) | 2.08 | 🟢 Normal | -0.029 |  |
| 2026-11-30 14:10:59 | Peradeniya (Mahaweli Ganga) | 2.38 | 🟢 Normal | -0.019 |  |
| 2026-11-30 14:09:03 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-11-30 14:08:30 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-11-30 14:08:00 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | -0.009 |  |
| 2026-11-30 14:07:48 | Glencourse (Kelani Ganga) | 10.05 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-11-30 14:07:36 | Holombuwa (Kelani Ganga) | 0.79 | 🟢 Normal | -0.010 |  |
| 2026-11-30 14:07:05 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-11-30 14:06:33 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.74 | 🟢 Normal | -0.039 |  |
| 2026-11-30 14:06:00 | Panadugama (Nilwala Ganga) | 5.60 | 🟡 Alert | -0.078 |  |
| 2026-11-30 14:05:53 | Padiyathalawa (Maduru Oya) | 0.43 | 🟢 Normal | -0.019 |  |
| 2026-11-30 14:05:16 | Ellagawa (Kalu Ganga) | 6.13 | 🟢 Normal | -0.067 |  |
| 2026-11-30 14:04:57 | Badalgama (Maha Oya) | 2.83 | 🟢 Normal | 0.000 |  |
| 2026-11-30 14:04:54 | Thawalama (Gin Ganga) | 1.88 | 🟢 Normal | -0.031 |  |
| 2026-11-30 14:04:39 | Kithulgala (Kelani Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-11-30 14:04:07 | Moragaswewa (Deduru Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-11-30 14:04:02 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 14:03:36 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-11-30 14:03:35 | Rathnapura (Kalu Ganga) | 2.20 | 🟢 Normal | -0.084 |  |
| 2026-11-30 14:03:34 | Yaka Wewa (Ma Oya) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-11-30 14:03:24 | Hanwella (Kelani Ganga) | 1.85 | 🟢 Normal | -0.050 |  |
| 2026-11-30 14:03:13 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | -0.049 |  |
| 2026-11-30 14:02:53 | Giriulla (Maha Oya) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-11-30 14:02:22 | Galgamuwa (Mee Oya) | 0.18 | 🟢 Normal | -0.010 |  |
| 2026-11-30 14:02:17 | Manampitiya (Mahaweli Ganga) | 0.87 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-11-30 14:02:12 | Thanthirimale (Malwathu Oya) | 1.24 | 🟢 Normal | -0.016 |  |
| 2026-11-30 14:02:10 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | -0.031 |  |
| 2026-11-30 14:02:06 | Pitabeddara (Nilwala Ganga) | 1.66 | 🟢 Normal | -0.040 |  |
| 2026-11-30 14:02:04 | Dunamale (Aththanagalu Oya) | 2.30 | 🟢 Normal | -0.010 |  |
| 2026-11-30 14:01:47 | Thaldena (Mahaweli Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-11-30 14:01:45 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | -0.011 |  |
| 2026-11-30 14:01:20 | Weraganthota (Mahaweli Ganga) | -1.19 | 🟢 Normal | 0.937 | 🔺 Rising |
| 2026-11-30 14:01:00 | Horowpothana (Yan Oya) | 2.03 | 🟢 Normal | -0.021 |  |
| 2026-11-30 14:00:56 | Putupaula (Kalu Ganga) | 1.00 | 🟢 Normal | -0.021 |  |
| 2026-11-30 14:00:50 | Thanamalwila (Kirindi Oya) | 1.47 | 🟢 Normal | -0.022 |  |
| 2026-11-30 14:00:22 | Nakkala (Kumbukkan Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 14:00:11 | Siyambalanduwa (Heda Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-11-30 14:00:01 | Nakkala (Kumbukkan Oya) | 0.85 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 14:09:03 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-11-30 14:06:00 | Panadugama (Nilwala Ganga) | 5.60 | 🟡 Alert | -0.078 |  |
| 2026-11-30 14:01:20 | Weraganthota (Mahaweli Ganga) | -1.19 | 🟢 Normal | 0.937 | 🔺 Rising |
| 2026-11-30 14:08:30 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-11-30 14:07:48 | Glencourse (Kelani Ganga) | 10.05 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-11-30 14:02:17 | Manampitiya (Mahaweli Ganga) | 0.87 | 🟢 Normal | 0.052 | 🔺 Rising |
| 2026-11-30 14:04:39 | Kithulgala (Kelani Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-11-30 14:00:22 | Nakkala (Kumbukkan Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 14:04:07 | Moragaswewa (Deduru Oya) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-11-30 14:07:05 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-11-30 14:03:34 | Yaka Wewa (Ma Oya) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-11-30 14:03:36 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-11-30 14:00:11 | Siyambalanduwa (Heda Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-11-30 14:01:47 | Thaldena (Mahaweli Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-11-30 14:04:02 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 14:04:57 | Badalgama (Maha Oya) | 2.83 | 🟢 Normal | 0.000 |  |
| 2026-11-30 13:22:47 | Urawa (Nilwala Ganga) | 1.13 | 🟢 Normal | -0.009 |  |
| 2026-11-30 14:08:00 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | -0.009 |  |
| 2026-11-30 14:02:04 | Dunamale (Aththanagalu Oya) | 2.30 | 🟢 Normal | -0.010 |  |
| 2026-11-30 14:02:53 | Giriulla (Maha Oya) | 1.55 | 🟢 Normal | -0.010 |  |
| 2026-11-30 14:07:36 | Holombuwa (Kelani Ganga) | 0.79 | 🟢 Normal | -0.010 |  |
| 2026-11-30 14:02:22 | Galgamuwa (Mee Oya) | 0.18 | 🟢 Normal | -0.010 |  |
| 2026-11-30 14:01:45 | Kuda Oya (Kirindi Oya) | 1.69 | 🟢 Normal | -0.011 |  |
| 2026-11-30 14:02:12 | Thanthirimale (Malwathu Oya) | 1.24 | 🟢 Normal | -0.016 |  |
| 2026-11-30 14:15:49 | Magura (Kalu Ganga) | 1.98 | 🟢 Normal | -0.018 |  |
| 2026-11-30 14:05:53 | Padiyathalawa (Maduru Oya) | 0.43 | 🟢 Normal | -0.019 |  |
| 2026-11-30 14:10:59 | Peradeniya (Mahaweli Ganga) | 2.38 | 🟢 Normal | -0.019 |  |
| 2026-11-30 14:00:56 | Putupaula (Kalu Ganga) | 1.00 | 🟢 Normal | -0.021 |  |
| 2026-11-30 14:01:00 | Horowpothana (Yan Oya) | 2.03 | 🟢 Normal | -0.021 |  |
| 2026-11-30 14:00:50 | Thanamalwila (Kirindi Oya) | 1.47 | 🟢 Normal | -0.022 |  |
| 2026-11-30 14:13:40 | Baddegama (Gin Ganga) | 2.08 | 🟢 Normal | -0.029 |  |
| 2026-11-30 14:04:54 | Thawalama (Gin Ganga) | 1.88 | 🟢 Normal | -0.031 |  |
| 2026-11-30 14:02:10 | Wellawaya (Kirindi Oya) | 1.23 | 🟢 Normal | -0.031 |  |
| 2026-11-30 14:06:33 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.74 | 🟢 Normal | -0.039 |  |
| 2026-11-30 14:02:06 | Pitabeddara (Nilwala Ganga) | 1.66 | 🟢 Normal | -0.040 |  |
| 2026-11-30 14:03:13 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | -0.049 |  |
| 2026-11-30 14:03:24 | Hanwella (Kelani Ganga) | 1.85 | 🟢 Normal | -0.050 |  |
| 2026-11-30 14:05:16 | Ellagawa (Kalu Ganga) | 6.13 | 🟢 Normal | -0.067 |  |
| 2026-11-30 14:03:35 | Rathnapura (Kalu Ganga) | 2.20 | 🟢 Normal | -0.084 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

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

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)