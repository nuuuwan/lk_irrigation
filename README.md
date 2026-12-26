# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--27_04:33:08-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **353,625 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **31** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 04:33:08 | Urawa (Nilwala Ganga) | 0.76 | 🟢 Normal | -0.008 |  |
| 2026-12-27 04:30:05 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | 0.248 | 🔺 Rising |
| 2026-12-27 04:26:22 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-27 04:19:54 | Thaldena (Mahaweli Ganga) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-27 04:14:16 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-27 04:11:15 | Panadugama (Nilwala Ganga) | 3.88 | 🟢 Normal | -0.050 |  |
| 2026-12-27 04:07:43 | Thalgahagoda (Nilwala Ganga) | 0.79 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-27 04:06:35 | Holombuwa (Kelani Ganga) | 0.51 | 🟢 Normal | -0.010 |  |
| 2026-12-27 04:06:05 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.091 |  |
| 2026-12-27 04:05:50 | Baddegama (Gin Ganga) | 1.62 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-27 04:05:26 | Rathnapura (Kalu Ganga) | 2.02 | 🟢 Normal | -0.030 |  |
| 2026-12-27 04:05:11 | Thawalama (Gin Ganga) | 1.92 | 🟢 Normal | -0.055 |  |
| 2026-12-27 04:05:01 | Badalgama (Maha Oya) | 2.40 | 🟢 Normal | -0.010 |  |
| 2026-12-27 04:04:56 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | -0.010 |  |
| 2026-12-27 04:04:31 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 04:04:05 | Dunamale (Aththanagalu Oya) | 0.96 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-27 04:03:13 | Siyambalanduwa (Heda Oya) | 1.46 | 🟢 Normal | -0.010 |  |
| 2026-12-27 04:03:09 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | -0.010 |  |
| 2026-12-27 04:03:05 | Glencourse (Kelani Ganga) | 9.14 | 🟢 Normal | 0.159 | 🔺 Rising |
| 2026-12-27 04:02:44 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-27 04:02:36 | Hanwella (Kelani Ganga) | 0.68 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-27 04:02:34 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-27 04:02:24 | Kithulgala (Kelani Ganga) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 04:01:51 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 04:01:40 | Nakkala (Kumbukkan Oya) | 1.51 | 🟢 Normal | -0.020 |  |
| 2026-12-27 04:01:38 | Peradeniya (Mahaweli Ganga) | 2.06 | 🟢 Normal | 0.000 |  |
| 2026-12-27 04:01:34 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 04:01:18 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | -0.010 |  |
| 2026-12-27 04:01:17 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-27 04:01:10 | Moragaswewa (Deduru Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-27 04:01:03 | Manampitiya (Mahaweli Ganga) | 3.12 | 🟡 Alert | -0.032 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 04:01:03 | Manampitiya (Mahaweli Ganga) | 3.12 | 🟡 Alert | -0.032 |  |
| 2026-12-27 04:30:05 | Putupaula (Kalu Ganga) | 0.80 | 🟢 Normal | 0.248 | 🔺 Rising |
| 2026-12-26 18:00:11 | Weraganthota (Mahaweli Ganga) | -0.65 | 🟢 Normal | 0.193 | 🔺 Rising |
| 2026-12-27 04:03:05 | Glencourse (Kelani Ganga) | 9.14 | 🟢 Normal | 0.159 | 🔺 Rising |
| 2026-12-27 04:05:50 | Baddegama (Gin Ganga) | 1.62 | 🟢 Normal | 0.075 | 🔺 Rising |
| 2026-12-27 03:07:52 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.85 | 🟢 Normal | 0.042 | 🔺 Rising |
| 2026-12-27 04:04:05 | Dunamale (Aththanagalu Oya) | 0.96 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-27 04:02:36 | Hanwella (Kelani Ganga) | 0.68 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-26 17:11:31 | Galgamuwa (Mee Oya) | 0.29 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 04:07:43 | Thalgahagoda (Nilwala Ganga) | 0.79 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-27 04:14:16 | Wellawaya (Kirindi Oya) | 1.31 | 🟢 Normal | 0.008 | 🔺 Rising |
| 2026-12-27 04:02:24 | Kithulgala (Kelani Ganga) | 1.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 04:01:10 | Moragaswewa (Deduru Oya) | 1.19 | 🟢 Normal | 0.000 |  |
| 2026-12-27 04:26:22 | Nawalapitiya (Mahaweli Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-27 04:01:34 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 04:02:44 | Giriulla (Maha Oya) | 1.21 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:03:58 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:10:35 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-27 04:02:34 | Deraniyagala (Kelani Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-27 04:04:31 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 03:00:14 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-27 04:19:54 | Thaldena (Mahaweli Ganga) | 0.91 | 🟢 Normal | 0.000 |  |
| 2026-12-26 18:02:14 | Thanthirimale (Malwathu Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-27 04:01:38 | Peradeniya (Mahaweli Ganga) | 2.06 | 🟢 Normal | 0.000 |  |
| 2026-12-27 04:01:17 | Kuda Oya (Kirindi Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-27 04:01:51 | Thanamalwila (Kirindi Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 04:33:08 | Urawa (Nilwala Ganga) | 0.76 | 🟢 Normal | -0.008 |  |
| 2026-12-27 04:03:13 | Siyambalanduwa (Heda Oya) | 1.46 | 🟢 Normal | -0.010 |  |
| 2026-12-27 04:05:01 | Badalgama (Maha Oya) | 2.40 | 🟢 Normal | -0.010 |  |
| 2026-12-27 04:06:35 | Holombuwa (Kelani Ganga) | 0.51 | 🟢 Normal | -0.010 |  |
| 2026-12-27 04:01:18 | Ellagawa (Kalu Ganga) | 5.10 | 🟢 Normal | -0.010 |  |
| 2026-12-27 04:04:56 | Katharagama (Menik Ganga) | 0.27 | 🟢 Normal | -0.010 |  |
| 2026-12-27 04:03:09 | Horowpothana (Yan Oya) | 2.17 | 🟢 Normal | -0.010 |  |
| 2026-12-27 04:01:40 | Nakkala (Kumbukkan Oya) | 1.51 | 🟢 Normal | -0.020 |  |
| 2026-12-27 04:05:26 | Rathnapura (Kalu Ganga) | 2.02 | 🟢 Normal | -0.030 |  |
| 2026-12-27 04:11:15 | Panadugama (Nilwala Ganga) | 3.88 | 🟢 Normal | -0.050 |  |
| 2026-12-27 04:05:11 | Thawalama (Gin Ganga) | 1.92 | 🟢 Normal | -0.055 |  |
| 2026-12-27 03:02:46 | Magura (Kalu Ganga) | 1.86 | 🟢 Normal | -0.058 |  |
| 2026-12-27 04:06:05 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.091 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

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

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)