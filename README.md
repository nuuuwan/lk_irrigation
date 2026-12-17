# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--17_07:34:53-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **344,764 measurements** from **39** stations.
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
| 2026-12-17 07:34:53 | Panadugama (Nilwala Ganga) | 3.56 | 🟢 Normal | -0.022 |  |
| 2026-12-17 07:25:51 | Baddegama (Gin Ganga) | 1.60 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-17 07:21:33 | Thalgahagoda (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:19:11 | Urawa (Nilwala Ganga) | 0.99 | 🟢 Normal | -0.008 |  |
| 2026-12-17 07:13:35 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-17 07:10:45 | Padiyathalawa (Maduru Oya) | 1.00 | 🟢 Normal | -0.009 |  |
| 2026-12-17 07:10:42 | Siyambalanduwa (Heda Oya) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:09:24 | Badalgama (Maha Oya) | 2.85 | 🟢 Normal | -0.009 |  |
| 2026-12-17 07:09:07 | Horowpothana (Yan Oya) | 2.26 | 🟢 Normal | -0.013 |  |
| 2026-12-17 07:08:51 | Putupaula (Kalu Ganga) | 0.68 | 🟢 Normal | -0.062 |  |
| 2026-12-17 07:08:50 | Rathnapura (Kalu Ganga) | 1.57 | 🟢 Normal | -0.018 |  |
| 2026-12-17 07:08:43 | Glencourse (Kelani Ganga) | 10.06 | 🟢 Normal | -0.018 |  |
| 2026-12-17 07:07:18 | Dunamale (Aththanagalu Oya) | 2.07 | 🟢 Normal | -0.019 |  |
| 2026-12-17 07:07:14 | Thanthirimale (Malwathu Oya) | 2.17 | 🟢 Normal | -0.002 |  |
| 2026-12-17 07:06:20 | Galgamuwa (Mee Oya) | 0.98 | 🟢 Normal | -0.003 |  |
| 2026-12-17 07:06:08 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:05:53 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | -0.010 |  |
| 2026-12-17 07:04:36 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:04:33 | Ellagawa (Kalu Ganga) | 5.36 | 🟢 Normal | -0.031 |  |
| 2026-12-17 07:04:19 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-17 07:04:15 | Holombuwa (Kelani Ganga) | 0.68 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-17 07:04:11 | Kithulgala (Kelani Ganga) | 1.63 | 🟢 Normal | -0.010 |  |
| 2026-12-17 07:03:56 | Moragaswewa (Deduru Oya) | 1.68 | 🟢 Normal | -0.029 |  |
| 2026-12-17 07:03:55 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:03:04 | Hanwella (Kelani Ganga) | 1.98 | 🟢 Normal | -0.044 |  |
| 2026-12-17 07:03:02 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:02:52 | Nagalagam Street (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:02:51 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | -0.020 |  |
| 2026-12-17 07:02:45 | Giriulla (Maha Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:02:44 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:02:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.90 | 🟢 Normal | -0.127 |  |
| 2026-12-17 07:01:47 | Wellawaya (Kirindi Oya) | 1.06 | 🟢 Normal | -0.010 |  |
| 2026-12-17 07:01:42 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-17 07:01:15 | Weraganthota (Mahaweli Ganga) | -1.07 | 🟢 Normal | -0.020 |  |
| 2026-12-17 07:01:10 | Thanamalwila (Kirindi Oya) | 1.16 | 🟢 Normal | -0.050 |  |
| 2026-12-17 07:01:04 | Peradeniya (Mahaweli Ganga) | 3.25 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:00:56 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:00:55 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:00:53 | Manampitiya (Mahaweli Ganga) | 2.80 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-17 07:00:22 | Nakkala (Kumbukkan Oya) | 1.27 | 🟢 Normal | -0.011 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 07:04:15 | Holombuwa (Kelani Ganga) | 0.68 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-17 07:04:19 | Deraniyagala (Kelani Ganga) | 0.81 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-17 07:00:53 | Manampitiya (Mahaweli Ganga) | 2.80 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-17 07:01:42 | Magura (Kalu Ganga) | 1.50 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-17 07:25:51 | Baddegama (Gin Ganga) | 1.60 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-17 07:13:35 | Thaldena (Mahaweli Ganga) | 0.79 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-17 07:00:56 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:03:02 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:02:45 | Giriulla (Maha Oya) | 1.58 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:06:08 | Pitabeddara (Nilwala Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:02:44 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:02:52 | Nagalagam Street (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:03:55 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:10:42 | Siyambalanduwa (Heda Oya) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:01:04 | Peradeniya (Mahaweli Ganga) | 3.25 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:21:33 | Thalgahagoda (Nilwala Ganga) | 0.74 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:04:36 | Kuda Oya (Kirindi Oya) | 1.53 | 🟢 Normal | 0.000 |  |
| 2026-12-17 07:07:14 | Thanthirimale (Malwathu Oya) | 2.17 | 🟢 Normal | -0.002 |  |
| 2026-12-17 07:06:20 | Galgamuwa (Mee Oya) | 0.98 | 🟢 Normal | -0.003 |  |
| 2026-12-17 07:19:11 | Urawa (Nilwala Ganga) | 0.99 | 🟢 Normal | -0.008 |  |
| 2026-12-17 07:10:45 | Padiyathalawa (Maduru Oya) | 1.00 | 🟢 Normal | -0.009 |  |
| 2026-12-17 07:09:24 | Badalgama (Maha Oya) | 2.85 | 🟢 Normal | -0.009 |  |
| 2026-12-17 07:05:53 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | -0.010 |  |
| 2026-12-17 07:01:47 | Wellawaya (Kirindi Oya) | 1.06 | 🟢 Normal | -0.010 |  |
| 2026-12-17 07:04:11 | Kithulgala (Kelani Ganga) | 1.63 | 🟢 Normal | -0.010 |  |
| 2026-12-17 07:00:22 | Nakkala (Kumbukkan Oya) | 1.27 | 🟢 Normal | -0.011 |  |
| 2026-12-17 07:09:07 | Horowpothana (Yan Oya) | 2.26 | 🟢 Normal | -0.013 |  |
| 2026-12-17 07:08:50 | Rathnapura (Kalu Ganga) | 1.57 | 🟢 Normal | -0.018 |  |
| 2026-12-17 07:08:43 | Glencourse (Kelani Ganga) | 10.06 | 🟢 Normal | -0.018 |  |
| 2026-12-17 07:07:18 | Dunamale (Aththanagalu Oya) | 2.07 | 🟢 Normal | -0.019 |  |
| 2026-12-17 07:02:51 | Thawalama (Gin Ganga) | 1.59 | 🟢 Normal | -0.020 |  |
| 2026-12-17 07:01:15 | Weraganthota (Mahaweli Ganga) | -1.07 | 🟢 Normal | -0.020 |  |
| 2026-12-17 07:34:53 | Panadugama (Nilwala Ganga) | 3.56 | 🟢 Normal | -0.022 |  |
| 2026-12-17 07:03:56 | Moragaswewa (Deduru Oya) | 1.68 | 🟢 Normal | -0.029 |  |
| 2026-12-17 07:04:33 | Ellagawa (Kalu Ganga) | 5.36 | 🟢 Normal | -0.031 |  |
| 2026-12-17 07:03:04 | Hanwella (Kelani Ganga) | 1.98 | 🟢 Normal | -0.044 |  |
| 2026-12-17 07:01:10 | Thanamalwila (Kirindi Oya) | 1.16 | 🟢 Normal | -0.050 |  |
| 2026-12-17 07:08:51 | Putupaula (Kalu Ganga) | 0.68 | 🟢 Normal | -0.062 |  |
| 2026-12-17 07:02:22 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.90 | 🟢 Normal | -0.127 |  |

## River Water Level Charts by Station

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)