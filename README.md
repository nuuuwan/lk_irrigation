# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--20_10:30:03-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **347,582 measurements** from **39** stations.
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
| 2026-12-20 10:30:03 | Thalgahagoda (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:19:58 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:18:29 | Panadugama (Nilwala Ganga) | 3.76 | 🟢 Normal | -0.016 |  |
| 2026-12-20 10:14:23 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.90 | 🟢 Normal | -0.059 |  |
| 2026-12-20 10:09:57 | Peradeniya (Mahaweli Ganga) | 2.30 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-20 10:08:34 | Pitabeddara (Nilwala Ganga) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:07:45 | Urawa (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.020 |  |
| 2026-12-20 10:07:40 | Putupaula (Kalu Ganga) | 0.43 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-20 10:07:13 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 10:07:05 | Nagalagam Street (Kelani Ganga) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:07:05 | Magura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:06:53 | Rathnapura (Kalu Ganga) | 1.23 | 🟢 Normal | -0.009 |  |
| 2026-12-20 10:06:50 | Horowpothana (Yan Oya) | 2.16 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-20 10:06:33 | Kithulgala (Kelani Ganga) | 1.25 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-20 10:06:27 | Dunamale (Aththanagalu Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:06:16 | Baddegama (Gin Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:05:28 | Thanthirimale (Malwathu Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:05:25 | Giriulla (Maha Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:04:43 | Thaldena (Mahaweli Ganga) | 1.01 | 🟢 Normal | -0.040 |  |
| 2026-12-20 10:04:41 | Holombuwa (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:04:31 | Hanwella (Kelani Ganga) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-20 10:04:30 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:04:11 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:03:28 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:03:16 | Glencourse (Kelani Ganga) | 9.56 | 🟢 Normal | -0.011 |  |
| 2026-12-20 10:03:15 | Moragaswewa (Deduru Oya) | 1.12 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 10:03:04 | Thawalama (Gin Ganga) | 1.63 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-20 10:02:43 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:02:43 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 10:02:21 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:02:16 | Weraganthota (Mahaweli Ganga) | -1.11 | 🟢 Normal | -0.051 |  |
| 2026-12-20 10:02:06 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-20 10:01:50 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:01:14 | Thanamalwila (Kirindi Oya) | 1.05 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 10:01:12 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 10:01:03 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:01:00 | Manampitiya (Mahaweli Ganga) | 2.51 | 🟢 Normal | 0.000 |  |
| 2026-12-20 09:59:53 | Nakkala (Kumbukkan Oya) | 1.26 | 🟢 Normal | 0.010 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 10:03:04 | Thawalama (Gin Ganga) | 1.63 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-20 10:06:33 | Kithulgala (Kelani Ganga) | 1.25 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-20 10:02:06 | Padiyathalawa (Maduru Oya) | 1.15 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-20 10:09:57 | Peradeniya (Mahaweli Ganga) | 2.30 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-12-20 10:01:12 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 10:02:43 | Deraniyagala (Kelani Ganga) | 0.59 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 10:01:14 | Thanamalwila (Kirindi Oya) | 1.05 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 10:03:15 | Moragaswewa (Deduru Oya) | 1.12 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 09:59:53 | Nakkala (Kumbukkan Oya) | 1.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 10:07:13 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 10:07:40 | Putupaula (Kalu Ganga) | 0.43 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-20 10:06:50 | Horowpothana (Yan Oya) | 2.16 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-20 10:01:50 | Wellawaya (Kirindi Oya) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:02:21 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:19:58 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:05:25 | Giriulla (Maha Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:04:30 | Galgamuwa (Mee Oya) | 0.40 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:07:05 | Magura (Kalu Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:08:34 | Pitabeddara (Nilwala Ganga) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:06:16 | Baddegama (Gin Ganga) | 1.25 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:07:05 | Nagalagam Street (Kelani Ganga) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:04:11 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:01:03 | Siyambalanduwa (Heda Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:06:27 | Dunamale (Aththanagalu Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:02:43 | Katharagama (Menik Ganga) | 0.54 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:03:28 | Badalgama (Maha Oya) | 2.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:04:41 | Holombuwa (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:01:00 | Manampitiya (Mahaweli Ganga) | 2.51 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:05:28 | Thanthirimale (Malwathu Oya) | 1.94 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:30:03 | Thalgahagoda (Nilwala Ganga) | 0.83 | 🟢 Normal | 0.000 |  |
| 2026-12-20 10:06:53 | Rathnapura (Kalu Ganga) | 1.23 | 🟢 Normal | -0.009 |  |
| 2026-12-20 10:04:31 | Hanwella (Kelani Ganga) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-12-20 09:01:24 | Ellagawa (Kalu Ganga) | 4.72 | 🟢 Normal | -0.010 |  |
| 2026-12-20 10:03:16 | Glencourse (Kelani Ganga) | 9.56 | 🟢 Normal | -0.011 |  |
| 2026-12-20 10:18:29 | Panadugama (Nilwala Ganga) | 3.76 | 🟢 Normal | -0.016 |  |
| 2026-12-20 10:07:45 | Urawa (Nilwala Ganga) | 1.08 | 🟢 Normal | -0.020 |  |
| 2026-12-20 10:04:43 | Thaldena (Mahaweli Ganga) | 1.01 | 🟢 Normal | -0.040 |  |
| 2026-12-20 10:02:16 | Weraganthota (Mahaweli Ganga) | -1.11 | 🟢 Normal | -0.051 |  |
| 2026-12-20 10:14:23 | Kalawellawa (Millakanda) (Kalu Ganga) | 1.90 | 🟢 Normal | -0.059 |  |

## River Water Level Charts by Station

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)