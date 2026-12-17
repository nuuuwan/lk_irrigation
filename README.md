# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--17_22:20:25-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **345,354 measurements** from **39** stations.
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
| 2026-12-17 22:20:25 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:14:54 | Padiyathalawa (Maduru Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:10:40 | Urawa (Nilwala Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:10:32 | Moragaswewa (Deduru Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:08:13 | Panadugama (Nilwala Ganga) | 3.25 | 🟢 Normal | -0.020 |  |
| 2026-12-17 22:06:58 | Putupaula (Kalu Ganga) | 0.68 | 🟢 Normal | -0.019 |  |
| 2026-12-17 22:06:35 | Rathnapura (Kalu Ganga) | 1.44 | 🟢 Normal | -0.010 |  |
| 2026-12-17 22:06:13 | Badalgama (Maha Oya) | 2.76 | 🟢 Normal | -0.010 |  |
| 2026-12-17 22:06:10 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:06:02 | Glencourse (Kelani Ganga) | 9.91 | 🟢 Normal | -0.010 |  |
| 2026-12-17 22:05:54 | Baddegama (Gin Ganga) | 1.26 | 🟢 Normal | -0.020 |  |
| 2026-12-17 22:05:13 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:04:56 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:04:47 | Thawalama (Gin Ganga) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-17 22:04:31 | Manampitiya (Mahaweli Ganga) | 2.30 | 🟢 Normal | -0.038 |  |
| 2026-12-17 22:04:27 | Nakkala (Kumbukkan Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:04:18 | Pitabeddara (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:04:18 | Holombuwa (Kelani Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:04:00 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:03:47 | Thalgahagoda (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-17 22:03:45 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | -0.019 |  |
| 2026-12-17 22:03:43 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.240 |  |
| 2026-12-17 22:03:16 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:03:11 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:03:05 | Giriulla (Maha Oya) | 1.51 | 🟢 Normal | -0.011 |  |
| 2026-12-17 22:02:49 | Magura (Kalu Ganga) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:02:24 | Dunamale (Aththanagalu Oya) | 1.77 | 🟢 Normal | -0.012 |  |
| 2026-12-17 22:02:18 | Hanwella (Kelani Ganga) | 1.69 | 🟢 Normal | -0.020 |  |
| 2026-12-17 22:02:15 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:02:05 | Siyambalanduwa (Heda Oya) | 0.99 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-17 22:01:52 | Ellagawa (Kalu Ganga) | 5.13 | 🟢 Normal | -0.010 |  |
| 2026-12-17 22:01:47 | Moragaswewa (Deduru Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:00:59 | Peradeniya (Mahaweli Ganga) | 2.93 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-17 22:00:56 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:00:30 | Wellawaya (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:00:14 | Moraketiya (Walawe Ganga) | 1.55 | 🟢 Normal | -0.102 |  |
| 2026-12-17 21:59:32 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-17 21:58:25 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-17 18:02:48 | Weraganthota (Mahaweli Ganga) | 0.14 | 🟢 Normal | 1.382 | 🔺 Rising |
| 2026-12-17 22:02:05 | Siyambalanduwa (Heda Oya) | 0.99 | 🟢 Normal | 0.091 | 🔺 Rising |
| 2026-12-17 22:00:59 | Peradeniya (Mahaweli Ganga) | 2.93 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-17 22:03:47 | Thalgahagoda (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-17 21:05:28 | Thaldena (Mahaweli Ganga) | 0.75 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-17 22:00:30 | Wellawaya (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:04:27 | Nakkala (Kumbukkan Oya) | 1.22 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:10:32 | Moragaswewa (Deduru Oya) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:02:15 | Nawalapitiya (Mahaweli Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:04:56 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:06:10 | Horowpothana (Yan Oya) | 2.19 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:02:49 | Magura (Kalu Ganga) | 1.45 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:04:18 | Pitabeddara (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:05:13 | Norwood (Kelani Ganga) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:14:54 | Padiyathalawa (Maduru Oya) | 0.96 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:03:11 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:20:25 | Katharagama (Menik Ganga) | 0.44 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:04:18 | Holombuwa (Kelani Ganga) | 0.66 | 🟢 Normal | 0.000 |  |
| 2026-12-17 18:01:30 | Thanthirimale (Malwathu Oya) | 2.10 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:10:40 | Urawa (Nilwala Ganga) | 0.89 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:04:00 | Kuda Oya (Kirindi Oya) | 1.51 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:03:16 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-17 22:06:35 | Rathnapura (Kalu Ganga) | 1.44 | 🟢 Normal | -0.010 |  |
| 2026-12-17 22:06:13 | Badalgama (Maha Oya) | 2.76 | 🟢 Normal | -0.010 |  |
| 2026-12-17 22:04:47 | Thawalama (Gin Ganga) | 1.54 | 🟢 Normal | -0.010 |  |
| 2026-12-17 22:01:52 | Ellagawa (Kalu Ganga) | 5.13 | 🟢 Normal | -0.010 |  |
| 2026-12-17 22:06:02 | Glencourse (Kelani Ganga) | 9.91 | 🟢 Normal | -0.010 |  |
| 2026-12-17 22:03:05 | Giriulla (Maha Oya) | 1.51 | 🟢 Normal | -0.011 |  |
| 2026-12-17 22:02:24 | Dunamale (Aththanagalu Oya) | 1.77 | 🟢 Normal | -0.012 |  |
| 2026-12-17 22:06:58 | Putupaula (Kalu Ganga) | 0.68 | 🟢 Normal | -0.019 |  |
| 2026-12-17 22:03:45 | Deraniyagala (Kelani Ganga) | 0.65 | 🟢 Normal | -0.019 |  |
| 2026-12-17 22:08:13 | Panadugama (Nilwala Ganga) | 3.25 | 🟢 Normal | -0.020 |  |
| 2026-12-17 22:02:18 | Hanwella (Kelani Ganga) | 1.69 | 🟢 Normal | -0.020 |  |
| 2026-12-17 18:02:45 | Galgamuwa (Mee Oya) | 0.95 | 🟢 Normal | -0.020 |  |
| 2026-12-17 22:05:54 | Baddegama (Gin Ganga) | 1.26 | 🟢 Normal | -0.020 |  |
| 2026-12-17 21:01:13 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.20 | 🟢 Normal | -0.021 |  |
| 2026-12-17 22:04:31 | Manampitiya (Mahaweli Ganga) | 2.30 | 🟢 Normal | -0.038 |  |
| 2026-12-17 22:00:14 | Moraketiya (Walawe Ganga) | 1.55 | 🟢 Normal | -0.102 |  |
| 2026-12-17 22:03:43 | Kithulgala (Kelani Ganga) | 1.58 | 🟢 Normal | -0.240 |  |

## River Water Level Charts by Station

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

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

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)