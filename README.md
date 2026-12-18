# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--18_21:15:07-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **346,217 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: No active alerts.
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **35** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 21:15:07 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:12:46 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:12:14 | Rathnapura (Kalu Ganga) | 1.32 | 🟢 Normal | -0.008 |  |
| 2026-12-18 21:08:45 | Kithulgala (Kelani Ganga) | 1.61 | 🟢 Normal | -0.230 |  |
| 2026-12-18 21:07:58 | Holombuwa (Kelani Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:07:35 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:07:01 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-18 21:06:22 | Baddegama (Gin Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:06:21 | Thawalama (Gin Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:05:53 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 21:05:48 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-18 21:05:34 | Panadugama (Nilwala Ganga) | 3.09 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:05:29 | Padiyathalawa (Maduru Oya) | 1.21 | 🟢 Normal | -0.122 |  |
| 2026-12-18 21:04:39 | Glencourse (Kelani Ganga) | 9.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 21:04:23 | Peradeniya (Mahaweli Ganga) | 2.82 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-18 21:04:09 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:03:58 | Dunamale (Aththanagalu Oya) | 1.36 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-18 21:03:41 | Thaldena (Mahaweli Ganga) | 0.76 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-18 21:03:40 | Siyambalanduwa (Heda Oya) | 0.96 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 21:03:35 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:03:30 | Badalgama (Maha Oya) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:03:02 | Kuda Oya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:02:41 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:02:39 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-12-18 21:02:28 | Thalgahagoda (Nilwala Ganga) | 0.49 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-18 21:02:09 | Hanwella (Kelani Ganga) | 1.50 | 🟢 Normal | -0.010 |  |
| 2026-12-18 21:01:41 | Magura (Kalu Ganga) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:01:31 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:01:29 | Horowpothana (Yan Oya) | 2.26 | 🟢 Normal | 1.127 | 🔺 Rising |
| 2026-12-18 21:01:25 | Thanamalwila (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:01:17 | Ellagawa (Kalu Ganga) | 4.90 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:01:05 | Manampitiya (Mahaweli Ganga) | 2.34 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 21:00:47 | Wellawaya (Kirindi Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:00:33 | Moragaswewa (Deduru Oya) | 1.08 | 🟢 Normal | -0.011 |  |
| 2026-12-18 21:00:26 | Nakkala (Kumbukkan Oya) | 1.18 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-18 21:01:29 | Horowpothana (Yan Oya) | 2.26 | 🟢 Normal | 1.127 | 🔺 Rising |
| 2026-12-18 21:03:58 | Dunamale (Aththanagalu Oya) | 1.36 | 🟢 Normal | 0.099 | 🔺 Rising |
| 2026-12-18 21:02:28 | Thalgahagoda (Nilwala Ganga) | 0.49 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-18 18:01:35 | Weraganthota (Mahaweli Ganga) | -1.08 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-18 21:07:01 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-18 21:03:41 | Thaldena (Mahaweli Ganga) | 0.76 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-18 21:05:48 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-18 21:04:23 | Peradeniya (Mahaweli Ganga) | 2.82 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-18 21:04:39 | Glencourse (Kelani Ganga) | 9.78 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 21:01:05 | Manampitiya (Mahaweli Ganga) | 2.34 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 21:05:53 | Moraketiya (Walawe Ganga) | 1.70 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 21:03:40 | Siyambalanduwa (Heda Oya) | 0.96 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-18 21:00:47 | Wellawaya (Kirindi Oya) | 1.01 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:00:26 | Nakkala (Kumbukkan Oya) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:01:31 | Nawalapitiya (Mahaweli Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:07:35 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-18 18:05:14 | Galgamuwa (Mee Oya) | 0.37 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:01:41 | Magura (Kalu Ganga) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:15:07 | Pitabeddara (Nilwala Ganga) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:12:46 | Norwood (Kelani Ganga) | 0.75 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:03:35 | Deraniyagala (Kelani Ganga) | 0.62 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:01:17 | Ellagawa (Kalu Ganga) | 4.90 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:06:22 | Baddegama (Gin Ganga) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:05:34 | Panadugama (Nilwala Ganga) | 3.09 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:04:09 | Katharagama (Menik Ganga) | 0.41 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:03:30 | Badalgama (Maha Oya) | 2.68 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:07:58 | Holombuwa (Kelani Ganga) | 0.64 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:06:21 | Thawalama (Gin Ganga) | 1.50 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:03:02 | Kuda Oya (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-12-18 21:01:25 | Thanamalwila (Kirindi Oya) | 1.05 | 🟢 Normal | 0.000 |  |
| 2026-12-18 20:17:52 | Urawa (Nilwala Ganga) | 0.84 | 🟢 Normal | -0.001 |  |
| 2026-12-18 21:12:14 | Rathnapura (Kalu Ganga) | 1.32 | 🟢 Normal | -0.008 |  |
| 2026-12-18 21:02:39 | Giriulla (Maha Oya) | 1.42 | 🟢 Normal | -0.010 |  |
| 2026-12-18 21:02:09 | Hanwella (Kelani Ganga) | 1.50 | 🟢 Normal | -0.010 |  |
| 2026-12-18 18:02:23 | Thanthirimale (Malwathu Oya) | 2.07 | 🟢 Normal | -0.010 |  |
| 2026-12-18 21:00:33 | Moragaswewa (Deduru Oya) | 1.08 | 🟢 Normal | -0.011 |  |
| 2026-12-18 20:03:53 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.25 | 🟢 Normal | -0.043 |  |
| 2026-12-18 21:05:29 | Padiyathalawa (Maduru Oya) | 1.21 | 🟢 Normal | -0.122 |  |
| 2026-12-18 21:08:45 | Kithulgala (Kelani Ganga) | 1.61 | 🟢 Normal | -0.230 |  |

## River Water Level Charts by Station

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)