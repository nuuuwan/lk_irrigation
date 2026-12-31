# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--31_08:03:09-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **357,328 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **22** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 08:03:09 | Hanwella (Kelani Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-31 08:03:03 | Giriulla (Maha Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-31 08:03:00 | Thawalama (Gin Ganga) | 1.81 | 🟢 Normal | -0.060 |  |
| 2026-12-31 08:02:26 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-31 08:02:12 | Kithulgala (Kelani Ganga) | 1.55 | 🟢 Normal | -0.366 |  |
| 2026-12-31 08:02:07 | Siyambalanduwa (Heda Oya) | 1.62 | 🟢 Normal | -0.073 |  |
| 2026-12-31 08:01:48 | Thaldena (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-31 08:01:32 | Ellagawa (Kalu Ganga) | 5.53 | 🟢 Normal | -0.060 |  |
| 2026-12-31 08:01:30 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-31 08:01:22 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-31 08:01:10 | Moragaswewa (Deduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-31 08:01:00 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | -0.041 |  |
| 2026-12-31 08:00:59 | Manampitiya (Mahaweli Ganga) | 3.10 | 🟡 Alert | -0.100 |  |
| 2026-12-31 08:00:56 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-31 08:00:55 | Nakkala (Kumbukkan Oya) | 1.64 | 🟢 Normal | -0.010 |  |
| 2026-12-31 08:00:33 | Weraganthota (Mahaweli Ganga) | -0.78 | 🟢 Normal | -0.175 |  |
| 2026-12-31 08:00:32 | Moraketiya (Walawe Ganga) | 2.71 | 🟢 Normal | 0.000 |  |
| 2026-12-31 07:40:22 | Galgamuwa (Mee Oya) | 0.38 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-31 07:36:22 | Baddegama (Gin Ganga) | 2.25 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-31 07:35:50 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-31 07:29:14 | Siyambalanduwa (Heda Oya) | 1.66 | 🟢 Normal | -0.073 |  |
| 2026-12-31 07:27:38 | Urawa (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 08:00:59 | Manampitiya (Mahaweli Ganga) | 3.10 | 🟡 Alert | -0.100 |  |
| 2026-12-31 07:04:31 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | 0.093 | 🔺 Rising |
| 2026-12-31 08:01:48 | Thaldena (Mahaweli Ganga) | 1.15 | 🟢 Normal | 0.059 | 🔺 Rising |
| 2026-12-31 08:00:56 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | 0.049 | 🔺 Rising |
| 2026-12-31 07:40:22 | Galgamuwa (Mee Oya) | 0.38 | 🟢 Normal | 0.032 | 🔺 Rising |
| 2026-12-31 07:07:09 | Putupaula (Kalu Ganga) | 0.89 | 🟢 Normal | 0.029 | 🔺 Rising |
| 2026-12-31 08:01:10 | Moragaswewa (Deduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-31 08:01:22 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-31 08:01:30 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-31 08:03:03 | Giriulla (Maha Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-31 07:35:50 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-31 07:02:20 | Norwood (Kelani Ganga) | 0.80 | 🟢 Normal | 0.000 |  |
| 2026-12-31 06:05:42 | Padiyathalawa (Maduru Oya) | 1.44 | 🟢 Normal | 0.000 |  |
| 2026-12-31 08:00:32 | Moraketiya (Walawe Ganga) | 2.71 | 🟢 Normal | 0.000 |  |
| 2026-12-31 07:15:13 | Dunamale (Aththanagalu Oya) | 1.03 | 🟢 Normal | 0.000 |  |
| 2026-12-31 08:02:26 | Katharagama (Menik Ganga) | 0.43 | 🟢 Normal | 0.000 |  |
| 2026-12-31 07:27:38 | Urawa (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-31 07:06:55 | Kuda Oya (Kirindi Oya) | 1.68 | 🟢 Normal | 0.000 |  |
| 2026-12-31 07:04:49 | Thanamalwila (Kirindi Oya) | 1.63 | 🟢 Normal | 0.000 |  |
| 2026-12-31 07:14:52 | Thanthirimale (Malwathu Oya) | 1.40 | 🟢 Normal | -0.005 |  |
| 2026-12-31 07:09:44 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | -0.009 |  |
| 2026-12-31 07:05:38 | Badalgama (Maha Oya) | 2.34 | 🟢 Normal | -0.009 |  |
| 2026-12-31 08:00:55 | Nakkala (Kumbukkan Oya) | 1.64 | 🟢 Normal | -0.010 |  |
| 2026-12-31 08:03:09 | Hanwella (Kelani Ganga) | 1.13 | 🟢 Normal | -0.010 |  |
| 2026-12-31 06:06:05 | Thalgahagoda (Nilwala Ganga) | 0.41 | 🟢 Normal | -0.018 |  |
| 2026-12-31 06:07:36 | Horowpothana (Yan Oya) | 3.12 | 🟢 Normal | -0.018 |  |
| 2026-12-31 07:01:35 | Glencourse (Kelani Ganga) | 9.38 | 🟢 Normal | -0.020 |  |
| 2026-12-31 07:02:41 | Panadugama (Nilwala Ganga) | 3.32 | 🟢 Normal | -0.022 |  |
| 2026-12-31 08:01:00 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | -0.041 |  |
| 2026-12-31 06:03:06 | Wellawaya (Kirindi Oya) | 1.41 | 🟢 Normal | -0.051 |  |
| 2026-12-31 07:06:21 | Magura (Kalu Ganga) | 2.16 | 🟢 Normal | -0.053 |  |
| 2026-12-31 08:03:00 | Thawalama (Gin Ganga) | 1.81 | 🟢 Normal | -0.060 |  |
| 2026-12-31 08:01:32 | Ellagawa (Kalu Ganga) | 5.53 | 🟢 Normal | -0.060 |  |
| 2026-12-31 08:02:07 | Siyambalanduwa (Heda Oya) | 1.62 | 🟢 Normal | -0.073 |  |
| 2026-12-31 07:02:43 | Peradeniya (Mahaweli Ganga) | 1.88 | 🟢 Normal | -0.089 |  |
| 2026-12-31 07:04:21 | Rathnapura (Kalu Ganga) | 1.92 | 🟢 Normal | -0.097 |  |
| 2026-12-31 07:07:26 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.22 | 🟢 Normal | -0.163 |  |
| 2026-12-31 08:00:33 | Weraganthota (Mahaweli Ganga) | -0.78 | 🟢 Normal | -0.175 |  |
| 2026-12-31 08:02:12 | Kithulgala (Kelani Ganga) | 1.55 | 🟢 Normal | -0.366 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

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

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)