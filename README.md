# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--28_10:19:38-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **354,746 measurements** from **39** stations.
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
| 2026-12-28 10:19:38 | Dunamale (Aththanagalu Oya) | 0.97 | 🟢 Normal | -0.009 |  |
| 2026-12-28 10:18:53 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:09:24 | Galgamuwa (Mee Oya) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:08:43 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:07:20 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:07:15 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:06:14 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:05:55 | Peradeniya (Mahaweli Ganga) | 1.86 | 🟢 Normal | 0.124 | 🔺 Rising |
| 2026-12-28 10:05:55 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.030 |  |
| 2026-12-28 10:05:38 | Giriulla (Maha Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:05:23 | Thawalama (Gin Ganga) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:05:20 | Glencourse (Kelani Ganga) | 9.30 | 🟢 Normal | -0.057 |  |
| 2026-12-28 10:05:00 | Badalgama (Maha Oya) | 2.28 | 🟢 Normal | -0.010 |  |
| 2026-12-28 10:04:35 | Nakkala (Kumbukkan Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:04:28 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:04:14 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 10:03:51 | Magura (Kalu Ganga) | 3.17 | 🟢 Normal | -0.196 |  |
| 2026-12-28 10:03:49 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:03:26 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | -0.010 |  |
| 2026-12-28 10:03:24 | Hanwella (Kelani Ganga) | 1.13 | 🟢 Normal | -0.020 |  |
| 2026-12-28 10:03:11 | Pitabeddara (Nilwala Ganga) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-28 10:02:46 | Rathnapura (Kalu Ganga) | 2.01 | 🟢 Normal | -0.102 |  |
| 2026-12-28 10:02:30 | Manampitiya (Mahaweli Ganga) | 1.96 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:02:29 | Thalgahagoda (Nilwala Ganga) | 0.52 | 🟢 Normal | -0.023 |  |
| 2026-12-28 10:02:27 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | -0.010 |  |
| 2026-12-28 10:02:24 | Padiyathalawa (Maduru Oya) | 1.11 | 🟢 Normal | -0.011 |  |
| 2026-12-28 10:02:24 | Siyambalanduwa (Heda Oya) | 1.11 | 🟢 Normal | -0.030 |  |
| 2026-12-28 10:02:21 | Ellagawa (Kalu Ganga) | 6.09 | 🟢 Normal | -0.063 |  |
| 2026-12-28 10:01:52 | Thanthirimale (Malwathu Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:01:50 | Putupaula (Kalu Ganga) | 1.03 | 🟢 Normal | -0.071 |  |
| 2026-12-28 10:01:48 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:01:44 | Urawa (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:01:43 | Panadugama (Nilwala Ganga) | 2.99 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:01:42 | Baddegama (Gin Ganga) | 1.88 | 🟢 Normal | -0.030 |  |
| 2026-12-28 10:01:10 | Nawalapitiya (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:01:10 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:01:08 | Kuda Oya (Kirindi Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:00:57 | Weraganthota (Mahaweli Ganga) | -1.17 | 🟢 Normal | -0.110 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-28 10:05:55 | Peradeniya (Mahaweli Ganga) | 1.86 | 🟢 Normal | 0.124 | 🔺 Rising |
| 2026-12-28 10:04:14 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.45 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 09:04:58 | Norwood (Kelani Ganga) | 0.72 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-28 10:07:20 | Kithulgala (Kelani Ganga) | 1.66 | 🟢 Normal | 0.000 |  |
| 2026-12-28 09:02:56 | Wellawaya (Kirindi Oya) | 1.28 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:04:35 | Nakkala (Kumbukkan Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:07:15 | Moragaswewa (Deduru Oya) | 1.06 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:01:10 | Nawalapitiya (Mahaweli Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:01:48 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:05:38 | Giriulla (Maha Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:03:49 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:09:24 | Galgamuwa (Mee Oya) | 0.23 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:01:43 | Panadugama (Nilwala Ganga) | 2.99 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:18:53 | Moraketiya (Walawe Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:04:28 | Katharagama (Menik Ganga) | 0.21 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:08:43 | Holombuwa (Kelani Ganga) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:02:30 | Manampitiya (Mahaweli Ganga) | 1.96 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:01:52 | Thanthirimale (Malwathu Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:05:23 | Thawalama (Gin Ganga) | 1.61 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:01:44 | Urawa (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:01:08 | Kuda Oya (Kirindi Oya) | 1.38 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:01:10 | Thanamalwila (Kirindi Oya) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-28 10:19:38 | Dunamale (Aththanagalu Oya) | 0.97 | 🟢 Normal | -0.009 |  |
| 2026-12-28 10:05:00 | Badalgama (Maha Oya) | 2.28 | 🟢 Normal | -0.010 |  |
| 2026-12-28 10:03:11 | Pitabeddara (Nilwala Ganga) | 1.11 | 🟢 Normal | -0.010 |  |
| 2026-12-28 10:02:27 | Deraniyagala (Kelani Ganga) | 0.57 | 🟢 Normal | -0.010 |  |
| 2026-12-28 10:03:26 | Thaldena (Mahaweli Ganga) | 0.78 | 🟢 Normal | -0.010 |  |
| 2026-12-28 10:02:24 | Padiyathalawa (Maduru Oya) | 1.11 | 🟢 Normal | -0.011 |  |
| 2026-12-28 10:03:24 | Hanwella (Kelani Ganga) | 1.13 | 🟢 Normal | -0.020 |  |
| 2026-12-28 10:02:29 | Thalgahagoda (Nilwala Ganga) | 0.52 | 🟢 Normal | -0.023 |  |
| 2026-12-28 10:02:24 | Siyambalanduwa (Heda Oya) | 1.11 | 🟢 Normal | -0.030 |  |
| 2026-12-28 10:05:55 | Nagalagam Street (Kelani Ganga) | 0.21 | 🟢 Normal | -0.030 |  |
| 2026-12-28 10:01:42 | Baddegama (Gin Ganga) | 1.88 | 🟢 Normal | -0.030 |  |
| 2026-12-28 10:05:20 | Glencourse (Kelani Ganga) | 9.30 | 🟢 Normal | -0.057 |  |
| 2026-12-28 10:02:21 | Ellagawa (Kalu Ganga) | 6.09 | 🟢 Normal | -0.063 |  |
| 2026-12-28 10:01:50 | Putupaula (Kalu Ganga) | 1.03 | 🟢 Normal | -0.071 |  |
| 2026-12-28 10:02:46 | Rathnapura (Kalu Ganga) | 2.01 | 🟢 Normal | -0.102 |  |
| 2026-12-28 10:00:57 | Weraganthota (Mahaweli Ganga) | -1.17 | 🟢 Normal | -0.110 |  |
| 2026-12-28 10:03:51 | Magura (Kalu Ganga) | 3.17 | 🟢 Normal | -0.196 |  |

## River Water Level Charts by Station

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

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

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)