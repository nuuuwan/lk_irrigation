# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--20_04:21:03-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **347,351 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **33** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 04:21:03 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:20:23 | Thalgahagoda (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.005 |  |
| 2026-12-20 04:11:18 | Kuda Oya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:11:11 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.064 |  |
| 2026-12-20 04:10:33 | Baddegama (Gin Ganga) | 1.20 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-20 04:09:39 | Rathnapura (Kalu Ganga) | 1.24 | 🟢 Normal | -0.019 |  |
| 2026-12-20 04:09:25 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:09:05 | Holombuwa (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:07:00 | Katharagama (Menik Ganga) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:06:59 | Urawa (Nilwala Ganga) | 1.19 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-20 04:05:56 | Magura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:05:22 | Thawalama (Gin Ganga) | 1.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 04:05:05 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.010 |  |
| 2026-12-20 04:04:58 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:04:45 | Panadugama (Nilwala Ganga) | 3.83 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:04:43 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:04:42 | Hanwella (Kelani Ganga) | 1.35 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-20 04:04:10 | Ellagawa (Kalu Ganga) | 4.76 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 04:03:49 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:03:35 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:03:34 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:03:30 | Glencourse (Kelani Ganga) | 9.66 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-20 04:03:28 | Badalgama (Maha Oya) | 2.61 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:03:25 | Dunamale (Aththanagalu Oya) | 0.00 | 🟢 Normal | -2.364 |  |
| 2026-12-20 04:03:20 | Giriulla (Maha Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:03:16 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 04:02:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.38 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-20 04:02:09 | Thanamalwila (Kirindi Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:01:59 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:01:34 | Peradeniya (Mahaweli Ganga) | 2.38 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:01:24 | Thaldena (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:01:21 | Moragaswewa (Deduru Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:01:20 | Manampitiya (Mahaweli Ganga) | 2.51 | 🟢 Normal | 0.011 | 🔺 Rising |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 04:03:30 | Glencourse (Kelani Ganga) | 9.66 | 🟢 Normal | 0.078 | 🔺 Rising |
| 2026-12-20 04:02:32 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.38 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-20 04:04:42 | Hanwella (Kelani Ganga) | 1.35 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-20 04:01:20 | Manampitiya (Mahaweli Ganga) | 2.51 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-20 04:03:16 | Deraniyagala (Kelani Ganga) | 0.61 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 04:04:10 | Ellagawa (Kalu Ganga) | 4.76 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 04:05:22 | Thawalama (Gin Ganga) | 1.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 04:06:59 | Urawa (Nilwala Ganga) | 1.19 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-20 04:10:33 | Baddegama (Gin Ganga) | 1.20 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-20 04:20:23 | Thalgahagoda (Nilwala Ganga) | 0.82 | 🟢 Normal | 0.005 |  |
| 2026-12-20 03:07:02 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:04:43 | Wellawaya (Kirindi Oya) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:03:49 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:01:21 | Moragaswewa (Deduru Oya) | 1.10 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:09:25 | Nawalapitiya (Mahaweli Ganga) | 1.07 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:01:59 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:03:20 | Giriulla (Maha Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-19 18:02:26 | Galgamuwa (Mee Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:05:56 | Magura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:04:55 | Pitabeddara (Nilwala Ganga) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:21:03 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:04:45 | Panadugama (Nilwala Ganga) | 3.83 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:59:24 | Padiyathalawa (Maduru Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:04:58 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:03:35 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:01:24 | Thaldena (Mahaweli Ganga) | 0.94 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:07:00 | Katharagama (Menik Ganga) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:03:28 | Badalgama (Maha Oya) | 2.61 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:09:05 | Holombuwa (Kelani Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:01:34 | Peradeniya (Mahaweli Ganga) | 2.38 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:11:18 | Kuda Oya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-20 04:02:09 | Thanamalwila (Kirindi Oya) | 0.99 | 🟢 Normal | 0.000 |  |
| 2026-12-20 03:14:27 | Horowpothana (Yan Oya) | 2.14 | 🟢 Normal | -0.005 |  |
| 2026-12-19 18:01:47 | Thanthirimale (Malwathu Oya) | 1.97 | 🟢 Normal | -0.010 |  |
| 2026-12-20 04:05:05 | Putupaula (Kalu Ganga) | 0.40 | 🟢 Normal | -0.010 |  |
| 2026-12-20 04:09:39 | Rathnapura (Kalu Ganga) | 1.24 | 🟢 Normal | -0.019 |  |
| 2026-12-20 04:11:11 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.064 |  |
| 2026-12-19 18:00:09 | Weraganthota (Mahaweli Ganga) | -1.13 | 🟢 Normal | -0.073 |  |
| 2026-12-20 04:03:25 | Dunamale (Aththanagalu Oya) | 0.00 | 🟢 Normal | -2.364 |  |

## River Water Level Charts by Station

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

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

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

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

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)