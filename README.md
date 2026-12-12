# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--12_06:36:55-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **340,242 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟠 Thanthirimale — Minor Flood; 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-12 06:36:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.52 | 🟢 Normal | -0.528 |  |
| 2026-12-12 06:34:07 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | -0.102 |  |
| 2026-12-12 06:16:31 | Panadugama (Nilwala Ganga) | 3.36 | 🟢 Normal | -0.029 |  |
| 2026-12-12 06:16:01 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-12 06:15:20 | Thalgahagoda (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-12 06:11:56 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.74 | 🟢 Normal | -0.528 |  |
| 2026-12-12 06:11:51 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-12 06:10:19 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | -0.019 |  |
| 2026-12-12 06:08:24 | Horowpothana (Yan Oya) | 2.31 | 🟢 Normal | 0.000 |  |
| 2026-12-12 06:08:15 | Nakkala (Kumbukkan Oya) | 1.58 | 🟢 Normal | -0.009 |  |
| 2026-12-12 06:07:45 | Hanwella (Kelani Ganga) | 1.63 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-12 06:07:29 | Urawa (Nilwala Ganga) | 0.79 | 🟢 Normal | -0.009 |  |
| 2026-12-12 06:06:08 | Peradeniya (Mahaweli Ganga) | 3.39 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-12 06:05:37 | Dunamale (Aththanagalu Oya) | 1.43 | 🟢 Normal | -0.011 |  |
| 2026-12-12 06:05:12 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 06:05:06 | Putupaula (Kalu Ganga) | 0.77 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-12 06:04:57 | Magura (Kalu Ganga) | 1.54 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-12 06:04:22 | Thaldena (Mahaweli Ganga) | 0.99 | 🟢 Normal | -0.020 |  |
| 2026-12-12 06:04:16 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | -1.091 |  |
| 2026-12-12 06:04:16 | Thawalama (Gin Ganga) | 1.68 | 🟢 Normal | -0.041 |  |
| 2026-12-12 06:03:43 | Nawalapitiya (Mahaweli Ganga) | 1.25 | 🟢 Normal | -1.091 |  |
| 2026-12-12 06:03:24 | Moraketiya (Walawe Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-12 06:03:20 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-12 06:03:19 | Kithulgala (Kelani Ganga) | 1.53 | 🟢 Normal | -0.060 |  |
| 2026-12-12 06:03:06 | Katharagama (Menik Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-12 06:02:58 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.031 |  |
| 2026-12-12 06:02:55 | Giriulla (Maha Oya) | 1.78 | 🟢 Normal | 0.000 |  |
| 2026-12-12 06:02:55 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 06:02:41 | Moragaswewa (Deduru Oya) | 1.62 | 🟢 Normal | -0.023 |  |
| 2026-12-12 06:02:26 | Rathnapura (Kalu Ganga) | 1.36 | 🟢 Normal | -0.010 |  |
| 2026-12-12 06:02:24 | Glencourse (Kelani Ganga) | 9.85 | 🟢 Normal | -0.098 |  |
| 2026-12-12 06:02:16 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 06:02:13 | Manampitiya (Mahaweli Ganga) | 3.24 | 🟡 Alert | -0.021 |  |
| 2026-12-12 06:02:11 | Thanamalwila (Kirindi Oya) | 1.02 | 🟢 Normal | -0.010 |  |
| 2026-12-12 06:02:07 | Badalgama (Maha Oya) | 3.02 | 🟢 Normal | -0.010 |  |
| 2026-12-12 06:02:04 | Ellagawa (Kalu Ganga) | 4.91 | 🟢 Normal | -0.020 |  |
| 2026-12-12 06:02:00 | Kuda Oya (Kirindi Oya) | 1.61 | 🟢 Normal | -0.011 |  |
| 2026-12-12 06:01:32 | Siyambalanduwa (Heda Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-12 06:00:53 | Pitabeddara (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-11 18:00:40 | Thanthirimale (Malwathu Oya) | 7.07 | 🟠 Minor Flood | -0.021 |  |
| 2026-12-12 06:02:13 | Manampitiya (Mahaweli Ganga) | 3.24 | 🟡 Alert | -0.021 |  |
| 2026-12-12 06:04:57 | Magura (Kalu Ganga) | 1.54 | 🟢 Normal | 0.083 | 🔺 Rising |
| 2026-12-12 06:15:20 | Thalgahagoda (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.048 | 🔺 Rising |
| 2026-12-12 06:11:51 | Baddegama (Gin Ganga) | 1.32 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-12 06:05:06 | Putupaula (Kalu Ganga) | 0.77 | 🟢 Normal | 0.025 | 🔺 Rising |
| 2026-12-12 06:06:08 | Peradeniya (Mahaweli Ganga) | 3.39 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-12 06:07:45 | Hanwella (Kelani Ganga) | 1.63 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-12 06:05:12 | Wellawaya (Kirindi Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-12 06:02:55 | Yaka Wewa (Ma Oya) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 06:02:55 | Giriulla (Maha Oya) | 1.78 | 🟢 Normal | 0.000 |  |
| 2026-12-12 06:08:24 | Horowpothana (Yan Oya) | 2.31 | 🟢 Normal | 0.000 |  |
| 2026-12-12 06:03:20 | Norwood (Kelani Ganga) | 0.82 | 🟢 Normal | 0.000 |  |
| 2026-12-12 06:02:16 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-12 06:16:01 | Padiyathalawa (Maduru Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-12 06:03:24 | Moraketiya (Walawe Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-12 06:01:32 | Siyambalanduwa (Heda Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-12 06:03:06 | Katharagama (Menik Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-12 06:08:15 | Nakkala (Kumbukkan Oya) | 1.58 | 🟢 Normal | -0.009 |  |
| 2026-12-12 06:07:29 | Urawa (Nilwala Ganga) | 0.79 | 🟢 Normal | -0.009 |  |
| 2026-12-12 06:02:11 | Thanamalwila (Kirindi Oya) | 1.02 | 🟢 Normal | -0.010 |  |
| 2026-12-12 06:02:26 | Rathnapura (Kalu Ganga) | 1.36 | 🟢 Normal | -0.010 |  |
| 2026-12-12 06:02:07 | Badalgama (Maha Oya) | 3.02 | 🟢 Normal | -0.010 |  |
| 2026-12-12 06:00:53 | Pitabeddara (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.010 |  |
| 2026-12-12 06:02:00 | Kuda Oya (Kirindi Oya) | 1.61 | 🟢 Normal | -0.011 |  |
| 2026-12-12 06:05:37 | Dunamale (Aththanagalu Oya) | 1.43 | 🟢 Normal | -0.011 |  |
| 2026-12-12 06:10:19 | Holombuwa (Kelani Ganga) | 0.80 | 🟢 Normal | -0.019 |  |
| 2026-12-12 06:02:04 | Ellagawa (Kalu Ganga) | 4.91 | 🟢 Normal | -0.020 |  |
| 2026-12-12 06:04:22 | Thaldena (Mahaweli Ganga) | 0.99 | 🟢 Normal | -0.020 |  |
| 2026-12-12 06:02:41 | Moragaswewa (Deduru Oya) | 1.62 | 🟢 Normal | -0.023 |  |
| 2026-12-12 06:16:31 | Panadugama (Nilwala Ganga) | 3.36 | 🟢 Normal | -0.029 |  |
| 2026-12-12 06:02:58 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.031 |  |
| 2026-12-12 06:04:16 | Thawalama (Gin Ganga) | 1.68 | 🟢 Normal | -0.041 |  |
| 2026-12-11 18:01:42 | Weraganthota (Mahaweli Ganga) | -0.24 | 🟢 Normal | -0.049 |  |
| 2026-12-12 06:03:19 | Kithulgala (Kelani Ganga) | 1.53 | 🟢 Normal | -0.060 |  |
| 2026-12-12 06:02:24 | Glencourse (Kelani Ganga) | 9.85 | 🟢 Normal | -0.098 |  |
| 2026-12-12 06:34:07 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | -0.102 |  |
| 2026-12-12 06:36:55 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.52 | 🟢 Normal | -0.528 |  |
| 2026-12-12 06:04:16 | Nawalapitiya (Mahaweli Ganga) | 1.24 | 🟢 Normal | -1.091 |  |

## River Water Level Charts by Station

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)