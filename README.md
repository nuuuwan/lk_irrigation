# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--05_15:22:26-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,329 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **41** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 15:22:26 | Dunamale (Aththanagalu Oya) | 1.96 | 🟢 Normal | -0.030 |  |
| 2026-12-05 15:13:15 | Urawa (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.132 | 🔺 Rising |
| 2026-12-05 15:10:08 | Magura (Kalu Ganga) | 2.89 | 🟢 Normal | -0.063 |  |
| 2026-12-05 15:09:01 | Rathnapura (Kalu Ganga) | 1.53 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 15:07:34 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:06:38 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.075 |  |
| 2026-12-05 15:06:33 | Baddegama (Gin Ganga) | 2.62 | 🟢 Normal | -0.071 |  |
| 2026-12-05 15:06:31 | Glencourse (Kelani Ganga) | 9.89 | 🟢 Normal | -0.030 |  |
| 2026-12-05 15:06:15 | Peradeniya (Mahaweli Ganga) | 2.65 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-05 15:05:51 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | -0.009 |  |
| 2026-12-05 15:05:21 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:05:19 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:05:17 | Galgamuwa (Mee Oya) | 0.51 | 🟢 Normal | 72.000 | 🔺 Rising |
| 2026-12-05 15:05:16 | Galgamuwa (Mee Oya) | 0.49 | 🟢 Normal | 72.000 | 🔺 Rising |
| 2026-12-05 15:05:16 | Holombuwa (Kelani Ganga) | 0.85 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-05 15:05:16 | Thawalama (Gin Ganga) | 2.20 | 🟢 Normal | -0.010 |  |
| 2026-12-05 15:05:13 | Padiyathalawa (Maduru Oya) | 1.56 | 🟢 Normal | -0.022 |  |
| 2026-12-05 15:04:53 | Thalgahagoda (Nilwala Ganga) | 1.52 | 🟡 Alert | 0.000 |  |
| 2026-12-05 15:04:40 | Badalgama (Maha Oya) | 2.75 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:04:32 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:04:31 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 15:04:05 | Thaldena (Mahaweli Ganga) | 1.04 | 🟢 Normal | -0.062 |  |
| 2026-12-05 15:03:40 | Pitabeddara (Nilwala Ganga) | 1.70 | 🟢 Normal | 0.255 | 🔺 Rising |
| 2026-12-05 15:03:27 | Moragaswewa (Deduru Oya) | 2.42 | 🟢 Normal | -0.020 |  |
| 2026-12-05 15:03:23 | Putupaula (Kalu Ganga) | 1.23 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 15:03:16 | Panadugama (Nilwala Ganga) | 4.58 | 🟢 Normal | -0.040 |  |
| 2026-12-05 15:02:33 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.97 | 🟢 Normal | -0.031 |  |
| 2026-12-05 15:02:32 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:02:17 | Giriulla (Maha Oya) | 1.53 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 15:02:11 | Ellagawa (Kalu Ganga) | 5.34 | 🟢 Normal | -0.041 |  |
| 2026-12-05 15:01:59 | Hanwella (Kelani Ganga) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:01:46 | Horowpothana (Yan Oya) | 3.11 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:01:43 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-05 15:01:33 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-05 15:01:28 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:01:21 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:01:17 | Thanthirimale (Malwathu Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:01:17 | Weraganthota (Mahaweli Ganga) | -0.97 | 🟢 Normal | -0.152 |  |
| 2026-12-05 15:01:10 | Manampitiya (Mahaweli Ganga) | 2.78 | 🟢 Normal | 0.097 | 🔺 Rising |
| 2026-12-05 15:01:02 | Nakkala (Kumbukkan Oya) | 1.71 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-05 15:00:55 | Siyambalanduwa (Heda Oya) | 0.99 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-05 15:04:53 | Thalgahagoda (Nilwala Ganga) | 1.52 | 🟡 Alert | 0.000 |  |
| 2026-12-05 15:05:17 | Galgamuwa (Mee Oya) | 0.51 | 🟢 Normal | 72.000 | 🔺 Rising |
| 2026-12-05 15:03:40 | Pitabeddara (Nilwala Ganga) | 1.70 | 🟢 Normal | 0.255 | 🔺 Rising |
| 2026-12-05 15:13:15 | Urawa (Nilwala Ganga) | 0.98 | 🟢 Normal | 0.132 | 🔺 Rising |
| 2026-12-05 15:01:10 | Manampitiya (Mahaweli Ganga) | 2.78 | 🟢 Normal | 0.097 | 🔺 Rising |
| 2026-12-05 15:01:02 | Nakkala (Kumbukkan Oya) | 1.71 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-05 15:01:43 | Wellawaya (Kirindi Oya) | 1.19 | 🟢 Normal | 0.050 | 🔺 Rising |
| 2026-12-05 15:06:15 | Peradeniya (Mahaweli Ganga) | 2.65 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-05 15:05:16 | Holombuwa (Kelani Ganga) | 0.85 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-05 15:09:01 | Rathnapura (Kalu Ganga) | 1.53 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 15:02:17 | Giriulla (Maha Oya) | 1.53 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 15:03:23 | Putupaula (Kalu Ganga) | 1.23 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 15:04:31 | Deraniyagala (Kelani Ganga) | 0.58 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-05 15:02:32 | Kithulgala (Kelani Ganga) | 1.75 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:01:28 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:01:46 | Horowpothana (Yan Oya) | 3.11 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:07:34 | Norwood (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:01:59 | Hanwella (Kelani Ganga) | 1.79 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:04:32 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:05:21 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:04:40 | Badalgama (Maha Oya) | 2.75 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:01:17 | Thanthirimale (Malwathu Oya) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:05:19 | Kuda Oya (Kirindi Oya) | 1.54 | 🟢 Normal | 0.000 |  |
| 2026-12-05 15:05:51 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | -0.009 |  |
| 2026-12-05 15:05:16 | Thawalama (Gin Ganga) | 2.20 | 🟢 Normal | -0.010 |  |
| 2026-12-05 15:00:55 | Siyambalanduwa (Heda Oya) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-05 15:01:33 | Nawalapitiya (Mahaweli Ganga) | 1.15 | 🟢 Normal | -0.010 |  |
| 2026-12-05 15:03:27 | Moragaswewa (Deduru Oya) | 2.42 | 🟢 Normal | -0.020 |  |
| 2026-12-05 15:05:13 | Padiyathalawa (Maduru Oya) | 1.56 | 🟢 Normal | -0.022 |  |
| 2026-12-05 15:06:31 | Glencourse (Kelani Ganga) | 9.89 | 🟢 Normal | -0.030 |  |
| 2026-12-05 15:22:26 | Dunamale (Aththanagalu Oya) | 1.96 | 🟢 Normal | -0.030 |  |
| 2026-12-05 15:02:33 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.97 | 🟢 Normal | -0.031 |  |
| 2026-12-05 15:03:16 | Panadugama (Nilwala Ganga) | 4.58 | 🟢 Normal | -0.040 |  |
| 2026-12-05 15:02:11 | Ellagawa (Kalu Ganga) | 5.34 | 🟢 Normal | -0.041 |  |
| 2026-12-05 15:04:05 | Thaldena (Mahaweli Ganga) | 1.04 | 🟢 Normal | -0.062 |  |
| 2026-12-05 15:10:08 | Magura (Kalu Ganga) | 2.89 | 🟢 Normal | -0.063 |  |
| 2026-12-05 15:06:33 | Baddegama (Gin Ganga) | 2.62 | 🟢 Normal | -0.071 |  |
| 2026-12-05 15:06:38 | Nagalagam Street (Kelani Ganga) | 0.43 | 🟢 Normal | -0.075 |  |
| 2026-12-05 15:01:17 | Weraganthota (Mahaweli Ganga) | -0.97 | 🟢 Normal | -0.152 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)