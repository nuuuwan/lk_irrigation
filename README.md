# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--20_00:10:31-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **347,217 measurements** from **39** stations.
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
| 2026-12-20 00:10:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.06 | 🟢 Normal | 2.687 | 🔺 Rising |
| 2026-12-20 00:10:28 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:09:24 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.01 | 🟢 Normal | 2.687 | 🔺 Rising |
| 2026-12-20 00:09:00 | Putupaula (Kalu Ganga) | 0.49 | 🟢 Normal | -0.029 |  |
| 2026-12-20 00:08:13 | Katharagama (Menik Ganga) | 0.47 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:07:16 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:07:13 | Baddegama (Gin Ganga) | 1.19 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-20 00:07:01 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | -0.002 |  |
| 2026-12-20 00:06:40 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:06:38 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-20 00:06:23 | Padiyathalawa (Maduru Oya) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-20 00:06:17 | Thalgahagoda (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:06:06 | Peradeniya (Mahaweli Ganga) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:05:46 | Manampitiya (Mahaweli Ganga) | 2.49 | 🟢 Normal | -0.010 |  |
| 2026-12-20 00:04:39 | Thanamalwila (Kirindi Oya) | 0.99 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 00:04:38 | Dunamale (Aththanagalu Oya) | 1.46 | 🟢 Normal | -0.067 |  |
| 2026-12-20 00:04:22 | Ellagawa (Kalu Ganga) | 4.76 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:04:07 | Rathnapura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:04:05 | Badalgama (Maha Oya) | 2.62 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:04:02 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:03:54 | Urawa (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:03:32 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:03:09 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-20 00:02:54 | Magura (Kalu Ganga) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:02:42 | Hanwella (Kelani Ganga) | 1.25 | 🟢 Normal | -0.020 |  |
| 2026-12-20 00:02:41 | Wellawaya (Kirindi Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:02:35 | Glencourse (Kelani Ganga) | 9.51 | 🟢 Normal | -0.020 |  |
| 2026-12-20 00:02:29 | Giriulla (Maha Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:02:22 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | -0.010 |  |
| 2026-12-20 00:02:14 | Panadugama (Nilwala Ganga) | 3.81 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-20 00:02:12 | Thalgahagoda (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:02:02 | Pitabeddara (Nilwala Ganga) | 1.36 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-20 00:01:43 | Nawalapitiya (Mahaweli Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:01:33 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:01:17 | Kuda Oya (Kirindi Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:00:45 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:00:44 | Moragaswewa (Deduru Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:00:16 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-20 00:10:31 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.06 | 🟢 Normal | 2.687 | 🔺 Rising |
| 2026-12-20 00:03:09 | Deraniyagala (Kelani Ganga) | 0.55 | 🟢 Normal | 0.061 | 🔺 Rising |
| 2026-12-20 00:02:02 | Pitabeddara (Nilwala Ganga) | 1.36 | 🟢 Normal | 0.058 | 🔺 Rising |
| 2026-12-20 00:07:13 | Baddegama (Gin Ganga) | 1.19 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-20 00:06:38 | Thawalama (Gin Ganga) | 1.76 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-20 00:02:14 | Panadugama (Nilwala Ganga) | 3.81 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-20 00:04:39 | Thanamalwila (Kirindi Oya) | 0.99 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-20 00:06:40 | Kithulgala (Kelani Ganga) | 1.70 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:02:41 | Wellawaya (Kirindi Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:00:45 | Nakkala (Kumbukkan Oya) | 1.24 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:00:44 | Moragaswewa (Deduru Oya) | 1.09 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:01:43 | Nawalapitiya (Mahaweli Ganga) | 1.08 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:01:33 | Yaka Wewa (Ma Oya) | 0.58 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:02:29 | Giriulla (Maha Oya) | 1.39 | 🟢 Normal | 0.000 |  |
| 2026-12-19 18:02:26 | Galgamuwa (Mee Oya) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:02:54 | Magura (Kalu Ganga) | 1.27 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:04:02 | Norwood (Kelani Ganga) | 0.73 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:04:22 | Ellagawa (Kalu Ganga) | 4.76 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:10:28 | Nagalagam Street (Kelani Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:07:16 | Moraketiya (Walawe Ganga) | 1.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:00:16 | Thaldena (Mahaweli Ganga) | 0.95 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:08:13 | Katharagama (Menik Ganga) | 0.47 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:04:05 | Badalgama (Maha Oya) | 2.62 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:03:32 | Holombuwa (Kelani Ganga) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:04:07 | Rathnapura (Kalu Ganga) | 1.26 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:06:06 | Peradeniya (Mahaweli Ganga) | 2.42 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:03:54 | Urawa (Nilwala Ganga) | 1.18 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:06:17 | Thalgahagoda (Nilwala Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:01:17 | Kuda Oya (Kirindi Oya) | 1.48 | 🟢 Normal | 0.000 |  |
| 2026-12-20 00:07:01 | Horowpothana (Yan Oya) | 2.15 | 🟢 Normal | -0.002 |  |
| 2026-12-20 00:02:22 | Siyambalanduwa (Heda Oya) | 0.88 | 🟢 Normal | -0.010 |  |
| 2026-12-20 00:05:46 | Manampitiya (Mahaweli Ganga) | 2.49 | 🟢 Normal | -0.010 |  |
| 2026-12-19 18:01:47 | Thanthirimale (Malwathu Oya) | 1.97 | 🟢 Normal | -0.010 |  |
| 2026-12-20 00:06:23 | Padiyathalawa (Maduru Oya) | 0.99 | 🟢 Normal | -0.010 |  |
| 2026-12-20 00:02:35 | Glencourse (Kelani Ganga) | 9.51 | 🟢 Normal | -0.020 |  |
| 2026-12-20 00:02:42 | Hanwella (Kelani Ganga) | 1.25 | 🟢 Normal | -0.020 |  |
| 2026-12-20 00:09:00 | Putupaula (Kalu Ganga) | 0.49 | 🟢 Normal | -0.029 |  |
| 2026-12-20 00:04:38 | Dunamale (Aththanagalu Oya) | 1.46 | 🟢 Normal | -0.067 |  |
| 2026-12-19 18:00:09 | Weraganthota (Mahaweli Ganga) | -1.13 | 🟢 Normal | -0.073 |  |

## River Water Level Charts by Station

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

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

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)