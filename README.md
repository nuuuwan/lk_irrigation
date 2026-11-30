# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--30_08:05:22-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **329,578 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert; 🟡 Panadugama — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **31** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 08:05:22 | Thawalama (Gin Ganga) | 2.08 | 🟢 Normal | -0.025 |  |
| 2026-11-30 08:05:07 | Hanwella (Kelani Ganga) | 2.04 | 🟢 Normal | -0.010 |  |
| 2026-11-30 08:05:02 | Peradeniya (Mahaweli Ganga) | 2.52 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-11-30 08:04:59 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-11-30 08:04:58 | Padiyathalawa (Maduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-11-30 08:04:44 | Panadugama (Nilwala Ganga) | 5.92 | 🟡 Alert | -0.054 |  |
| 2026-11-30 08:04:34 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-11-30 08:04:27 | Rathnapura (Kalu Ganga) | 2.72 | 🟢 Normal | -0.118 |  |
| 2026-11-30 08:04:02 | Deraniyagala (Kelani Ganga) | 0.73 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-11-30 08:03:57 | Thaldena (Mahaweli Ganga) | 0.48 | 🟢 Normal | -0.010 |  |
| 2026-11-30 08:03:56 | Putupaula (Kalu Ganga) | 1.22 | 🟢 Normal | -0.020 |  |
| 2026-11-30 08:03:40 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 08:03:33 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.090 |  |
| 2026-11-30 08:03:27 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-11-30 08:03:26 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-11-30 08:03:17 | Thanamalwila (Kirindi Oya) | 1.49 | 🟢 Normal | -0.010 |  |
| 2026-11-30 08:03:09 | Thanthirimale (Malwathu Oya) | 1.27 | 🟢 Normal | -0.011 |  |
| 2026-11-30 08:03:07 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-11-30 08:03:04 | Giriulla (Maha Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-11-30 08:03:04 | Glencourse (Kelani Ganga) | 10.21 | 🟢 Normal | -0.010 |  |
| 2026-11-30 08:02:47 | Badalgama (Maha Oya) | 2.86 | 🟢 Normal | -0.010 |  |
| 2026-11-30 08:02:32 | Manampitiya (Mahaweli Ganga) | 0.90 | 🟢 Normal | -0.049 |  |
| 2026-11-30 08:02:05 | Kuda Oya (Kirindi Oya) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-11-30 08:01:42 | Nakkala (Kumbukkan Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 08:01:39 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | -0.200 |  |
| 2026-11-30 08:00:55 | Horowpothana (Yan Oya) | 2.12 | 🟢 Normal | -0.011 |  |
| 2026-11-30 08:00:47 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-11-30 08:00:41 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-11-30 08:00:38 | Siyambalanduwa (Heda Oya) | 0.64 | 🟢 Normal | -0.011 |  |
| 2026-11-30 07:31:35 | Panadugama (Nilwala Ganga) | 5.95 | 🟡 Alert | -0.054 |  |
| 2026-11-30 07:25:38 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 08:03:07 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-11-30 08:04:44 | Panadugama (Nilwala Ganga) | 5.92 | 🟡 Alert | -0.054 |  |
| 2026-11-30 08:05:02 | Peradeniya (Mahaweli Ganga) | 2.52 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-11-30 08:04:02 | Deraniyagala (Kelani Ganga) | 0.73 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-11-30 07:17:56 | Baddegama (Gin Ganga) | 2.20 | 🟢 Normal | 0.018 | 🔺 Rising |
| 2026-11-30 08:00:41 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-11-30 08:04:34 | Wellawaya (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-11-30 08:01:42 | Nakkala (Kumbukkan Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 08:00:47 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-11-30 08:03:27 | Nawalapitiya (Mahaweli Ganga) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:01:47 | Yaka Wewa (Ma Oya) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-11-30 08:03:04 | Giriulla (Maha Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:02:42 | Galgamuwa (Mee Oya) | 0.19 | 🟢 Normal | 0.000 |  |
| 2026-11-30 08:04:59 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:07:34 | Ellagawa (Kalu Ganga) | 6.30 | 🟢 Normal | 0.000 |  |
| 2026-11-30 08:04:58 | Padiyathalawa (Maduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-11-30 08:03:26 | Moraketiya (Walawe Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-11-30 07:02:52 | Dunamale (Aththanagalu Oya) | 2.40 | 🟢 Normal | 0.000 |  |
| 2026-11-30 08:03:40 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 08:02:05 | Kuda Oya (Kirindi Oya) | 1.77 | 🟢 Normal | 0.000 |  |
| 2026-11-30 08:03:57 | Thaldena (Mahaweli Ganga) | 0.48 | 🟢 Normal | -0.010 |  |
| 2026-11-30 08:03:04 | Glencourse (Kelani Ganga) | 10.21 | 🟢 Normal | -0.010 |  |
| 2026-11-30 08:05:07 | Hanwella (Kelani Ganga) | 2.04 | 🟢 Normal | -0.010 |  |
| 2026-11-30 08:03:17 | Thanamalwila (Kirindi Oya) | 1.49 | 🟢 Normal | -0.010 |  |
| 2026-11-30 08:02:47 | Badalgama (Maha Oya) | 2.86 | 🟢 Normal | -0.010 |  |
| 2026-11-30 07:04:03 | Holombuwa (Kelani Ganga) | 0.85 | 🟢 Normal | -0.011 |  |
| 2026-11-30 08:00:38 | Siyambalanduwa (Heda Oya) | 0.64 | 🟢 Normal | -0.011 |  |
| 2026-11-30 08:00:55 | Horowpothana (Yan Oya) | 2.12 | 🟢 Normal | -0.011 |  |
| 2026-11-30 08:03:09 | Thanthirimale (Malwathu Oya) | 1.27 | 🟢 Normal | -0.011 |  |
| 2026-11-30 08:03:56 | Putupaula (Kalu Ganga) | 1.22 | 🟢 Normal | -0.020 |  |
| 2026-11-30 08:05:22 | Thawalama (Gin Ganga) | 2.08 | 🟢 Normal | -0.025 |  |
| 2026-11-30 07:14:48 | Urawa (Nilwala Ganga) | 1.24 | 🟢 Normal | -0.027 |  |
| 2026-11-30 08:02:32 | Manampitiya (Mahaweli Ganga) | 0.90 | 🟢 Normal | -0.049 |  |
| 2026-11-30 07:17:33 | Magura (Kalu Ganga) | 2.37 | 🟢 Normal | -0.068 |  |
| 2026-11-30 08:03:33 | Nagalagam Street (Kelani Ganga) | 0.55 | 🟢 Normal | -0.090 |  |
| 2026-11-30 08:04:27 | Rathnapura (Kalu Ganga) | 2.72 | 🟢 Normal | -0.118 |  |
| 2026-11-30 08:01:39 | Kithulgala (Kelani Ganga) | 1.67 | 🟢 Normal | -0.200 |  |
| 2026-11-30 06:01:02 | Pitabeddara (Nilwala Ganga) | 2.65 | 🟢 Normal | -0.242 |  |
| 2026-11-30 07:11:36 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.10 | 🟢 Normal | -1.103 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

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

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)