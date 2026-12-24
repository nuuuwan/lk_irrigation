# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--24_05:31:45-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **350,972 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **34** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 05:31:45 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | -0.009 |  |
| 2026-12-24 05:14:33 | Thaldena (Mahaweli Ganga) | 0.68 | 🟢 Normal | -0.012 |  |
| 2026-12-24 05:13:29 | Magura (Kalu Ganga) | 2.98 | 🟢 Normal | -396.000 |  |
| 2026-12-24 05:13:27 | Magura (Kalu Ganga) | 3.20 | 🟢 Normal | -396.000 |  |
| 2026-12-24 05:11:09 | Urawa (Nilwala Ganga) | 0.89 | 🟢 Normal | -0.007 |  |
| 2026-12-24 05:10:57 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.78 | 🟢 Normal | 0.440 | 🔺 Rising |
| 2026-12-24 05:10:10 | Rathnapura (Kalu Ganga) | 1.30 | 🟢 Normal | -0.059 |  |
| 2026-12-24 05:09:33 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.085 |  |
| 2026-12-24 05:08:35 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-24 05:07:25 | Hanwella (Kelani Ganga) | 0.91 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-24 05:07:06 | Panadugama (Nilwala Ganga) | 4.05 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-24 05:06:00 | Holombuwa (Kelani Ganga) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:05:28 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:04:27 | Manampitiya (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.028 |  |
| 2026-12-24 05:04:18 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-24 05:03:19 | Glencourse (Kelani Ganga) | 9.22 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:03:10 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:03:08 | Peradeniya (Mahaweli Ganga) | 1.99 | 🟢 Normal | -0.010 |  |
| 2026-12-24 05:03:04 | Ellagawa (Kalu Ganga) | 4.69 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:03:02 | Dunamale (Aththanagalu Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:02:56 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:02:44 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:02:43 | Padiyathalawa (Maduru Oya) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:02:37 | Siyambalanduwa (Heda Oya) | 0.87 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-24 05:02:21 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-24 05:02:09 | Giriulla (Maha Oya) | 1.18 | 🟢 Normal | 0.179 | 🔺 Rising |
| 2026-12-24 05:02:04 | Moraketiya (Walawe Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:01:58 | Moragaswewa (Deduru Oya) | 0.55 | 🟢 Normal | -0.021 |  |
| 2026-12-24 05:01:47 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:01:22 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:01:16 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:00:41 | Thalgahagoda (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:00:31 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-24 04:59:54 | Thalgahagoda (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-24 05:10:57 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.78 | 🟢 Normal | 0.440 | 🔺 Rising |
| 2026-12-24 05:02:09 | Giriulla (Maha Oya) | 1.18 | 🟢 Normal | 0.179 | 🔺 Rising |
| 2026-12-24 05:02:37 | Siyambalanduwa (Heda Oya) | 0.87 | 🟢 Normal | 0.055 | 🔺 Rising |
| 2026-12-24 05:07:25 | Hanwella (Kelani Ganga) | 0.91 | 🟢 Normal | 0.038 | 🔺 Rising |
| 2026-12-24 05:04:18 | Nakkala (Kumbukkan Oya) | 1.06 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-24 05:07:06 | Panadugama (Nilwala Ganga) | 4.05 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-24 05:08:35 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-23 18:04:10 | Weraganthota (Mahaweli Ganga) | -1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:01:22 | Nawalapitiya (Mahaweli Ganga) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:01:47 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:02:53 | Horowpothana (Yan Oya) | 2.11 | 🟢 Normal | 0.000 |  |
| 2026-12-23 18:03:13 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:21:32 | Pitabeddara (Nilwala Ganga) | 1.60 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:02:44 | Norwood (Kelani Ganga) | 0.71 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:03:04 | Ellagawa (Kalu Ganga) | 4.69 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:05:28 | Baddegama (Gin Ganga) | 1.74 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:02:43 | Padiyathalawa (Maduru Oya) | 0.90 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:03:19 | Glencourse (Kelani Ganga) | 9.22 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:02:04 | Moraketiya (Walawe Ganga) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:03:02 | Dunamale (Aththanagalu Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:03:10 | Badalgama (Maha Oya) | 2.35 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:06:00 | Holombuwa (Kelani Ganga) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-12-24 04:07:13 | Thawalama (Gin Ganga) | 1.84 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:00:41 | Thalgahagoda (Nilwala Ganga) | 0.77 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:01:16 | Kuda Oya (Kirindi Oya) | 1.41 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:02:56 | Thanamalwila (Kirindi Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-24 05:11:09 | Urawa (Nilwala Ganga) | 0.89 | 🟢 Normal | -0.007 |  |
| 2026-12-24 05:31:45 | Deraniyagala (Kelani Ganga) | 0.42 | 🟢 Normal | -0.009 |  |
| 2026-12-24 05:03:08 | Peradeniya (Mahaweli Ganga) | 1.99 | 🟢 Normal | -0.010 |  |
| 2026-12-24 05:02:21 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | -0.010 |  |
| 2026-12-24 05:00:31 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | -0.010 |  |
| 2026-12-24 05:14:33 | Thaldena (Mahaweli Ganga) | 0.68 | 🟢 Normal | -0.012 |  |
| 2026-12-23 18:03:18 | Thanthirimale (Malwathu Oya) | 1.30 | 🟢 Normal | -0.020 |  |
| 2026-12-24 05:01:58 | Moragaswewa (Deduru Oya) | 0.55 | 🟢 Normal | -0.021 |  |
| 2026-12-24 04:05:48 | Putupaula (Kalu Ganga) | 0.36 | 🟢 Normal | -0.023 |  |
| 2026-12-24 05:04:27 | Manampitiya (Mahaweli Ganga) | 1.28 | 🟢 Normal | -0.028 |  |
| 2026-12-24 05:10:10 | Rathnapura (Kalu Ganga) | 1.30 | 🟢 Normal | -0.059 |  |
| 2026-12-24 05:09:33 | Nagalagam Street (Kelani Ganga) | 0.46 | 🟢 Normal | -0.085 |  |
| 2026-12-24 05:13:29 | Magura (Kalu Ganga) | 2.98 | 🟢 Normal | -396.000 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)