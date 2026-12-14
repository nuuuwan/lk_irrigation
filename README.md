# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--14_08:23:52-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **342,125 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **38** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 08:23:52 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-14 08:11:25 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-14 08:10:09 | Padiyathalawa (Maduru Oya) | 1.49 | 🟢 Normal | -0.009 |  |
| 2026-12-14 08:09:10 | Magura (Kalu Ganga) | 2.29 | 🟢 Normal | -0.099 |  |
| 2026-12-14 08:09:07 | Moragaswewa (Deduru Oya) | 4.14 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-14 08:07:02 | Dunamale (Aththanagalu Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-14 08:06:32 | Baddegama (Gin Ganga) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-14 08:05:10 | Giriulla (Maha Oya) | 2.33 | 🟢 Normal | 0.150 | 🔺 Rising |
| 2026-12-14 08:05:01 | Putupaula (Kalu Ganga) | 0.98 | 🟢 Normal | -0.020 |  |
| 2026-12-14 08:04:57 | Holombuwa (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-14 08:04:42 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | -0.035 |  |
| 2026-12-14 08:04:23 | Moraketiya (Walawe Ganga) | 1.66 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-14 08:03:47 | Ellagawa (Kalu Ganga) | 5.62 | 🟢 Normal | -0.029 |  |
| 2026-12-14 08:03:37 | Hanwella (Kelani Ganga) | 2.27 | 🟢 Normal | -0.051 |  |
| 2026-12-14 08:03:32 | Thanthirimale (Malwathu Oya) | 2.58 | 🟢 Normal | 0.000 |  |
| 2026-12-14 08:03:32 | Deraniyagala (Kelani Ganga) | 0.56 | 🟢 Normal | -0.069 |  |
| 2026-12-14 08:03:29 | Galgamuwa (Mee Oya) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-14 08:03:28 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-14 08:03:21 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | -0.031 |  |
| 2026-12-14 08:03:08 | Weraganthota (Mahaweli Ganga) | -0.02 | 🟢 Normal | 0.106 | 🔺 Rising |
| 2026-12-14 08:03:05 | Panadugama (Nilwala Ganga) | 3.33 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-14 08:02:58 | Wellawaya (Kirindi Oya) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-14 08:02:39 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.51 | 🟢 Normal | -0.030 |  |
| 2026-12-14 08:02:31 | Badalgama (Maha Oya) | 3.26 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-14 08:02:29 | Katharagama (Menik Ganga) | -0.02 | 🟢 Normal | -0.010 |  |
| 2026-12-14 08:02:29 | Rathnapura (Kalu Ganga) | 1.96 | 🟢 Normal | -0.069 |  |
| 2026-12-14 08:02:27 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-14 08:02:21 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 08:02:12 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | -0.017 |  |
| 2026-12-14 08:02:11 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | -0.010 |  |
| 2026-12-14 08:02:09 | Glencourse (Kelani Ganga) | 10.13 | 🟢 Normal | -0.116 |  |
| 2026-12-14 08:02:08 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | -0.030 |  |
| 2026-12-14 08:01:51 | Manampitiya (Mahaweli Ganga) | 3.63 | 🟡 Alert | 0.114 | 🔺 Rising |
| 2026-12-14 08:01:38 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-14 08:01:15 | Nakkala (Kumbukkan Oya) | 1.52 | 🟢 Normal | -0.030 |  |
| 2026-12-14 08:01:15 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.121 |  |
| 2026-12-14 08:01:10 | Giriulla (Maha Oya) | 2.32 | 🟢 Normal | 0.150 | 🔺 Rising |
| 2026-12-14 08:01:07 | Horowpothana (Yan Oya) | 2.37 | 🟢 Normal | -0.020 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-14 08:01:51 | Manampitiya (Mahaweli Ganga) | 3.63 | 🟡 Alert | 0.114 | 🔺 Rising |
| 2026-12-14 08:05:10 | Giriulla (Maha Oya) | 2.33 | 🟢 Normal | 0.150 | 🔺 Rising |
| 2026-12-14 08:03:08 | Weraganthota (Mahaweli Ganga) | -0.02 | 🟢 Normal | 0.106 | 🔺 Rising |
| 2026-12-14 08:03:05 | Panadugama (Nilwala Ganga) | 3.33 | 🟢 Normal | 0.067 | 🔺 Rising |
| 2026-12-14 07:00:08 | Thalgahagoda (Nilwala Ganga) | 0.70 | 🟢 Normal | 0.054 | 🔺 Rising |
| 2026-12-14 08:02:31 | Badalgama (Maha Oya) | 3.26 | 🟢 Normal | 0.053 | 🔺 Rising |
| 2026-12-14 08:04:23 | Moraketiya (Walawe Ganga) | 1.66 | 🟢 Normal | 0.013 | 🔺 Rising |
| 2026-12-14 08:09:07 | Moragaswewa (Deduru Oya) | 4.14 | 🟢 Normal | 0.009 | 🔺 Rising |
| 2026-12-14 08:02:27 | Nawalapitiya (Mahaweli Ganga) | 1.29 | 🟢 Normal | 0.000 |  |
| 2026-12-14 08:02:21 | Yaka Wewa (Ma Oya) | 0.57 | 🟢 Normal | 0.000 |  |
| 2026-12-14 08:11:25 | Norwood (Kelani Ganga) | 0.87 | 🟢 Normal | 0.000 |  |
| 2026-12-14 08:04:57 | Holombuwa (Kelani Ganga) | 0.79 | 🟢 Normal | 0.000 |  |
| 2026-12-14 08:03:32 | Thanthirimale (Malwathu Oya) | 2.58 | 🟢 Normal | 0.000 |  |
| 2026-12-14 08:23:52 | Urawa (Nilwala Ganga) | 0.88 | 🟢 Normal | 0.000 |  |
| 2026-12-14 08:01:38 | Kuda Oya (Kirindi Oya) | 1.56 | 🟢 Normal | 0.000 |  |
| 2026-12-14 08:10:09 | Padiyathalawa (Maduru Oya) | 1.49 | 🟢 Normal | -0.009 |  |
| 2026-12-14 08:03:29 | Galgamuwa (Mee Oya) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-14 08:07:02 | Dunamale (Aththanagalu Oya) | 1.25 | 🟢 Normal | -0.010 |  |
| 2026-12-14 08:03:28 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-14 08:02:58 | Wellawaya (Kirindi Oya) | 0.93 | 🟢 Normal | -0.010 |  |
| 2026-12-14 08:06:32 | Baddegama (Gin Ganga) | 1.35 | 🟢 Normal | -0.010 |  |
| 2026-12-14 08:02:11 | Kithulgala (Kelani Ganga) | 1.68 | 🟢 Normal | -0.010 |  |
| 2026-12-14 08:02:29 | Katharagama (Menik Ganga) | -0.02 | 🟢 Normal | -0.010 |  |
| 2026-12-14 08:02:12 | Pitabeddara (Nilwala Ganga) | 1.00 | 🟢 Normal | -0.017 |  |
| 2026-12-14 08:05:01 | Putupaula (Kalu Ganga) | 0.98 | 🟢 Normal | -0.020 |  |
| 2026-12-14 08:01:07 | Horowpothana (Yan Oya) | 2.37 | 🟢 Normal | -0.020 |  |
| 2026-12-14 08:03:47 | Ellagawa (Kalu Ganga) | 5.62 | 🟢 Normal | -0.029 |  |
| 2026-12-14 08:01:15 | Nakkala (Kumbukkan Oya) | 1.52 | 🟢 Normal | -0.030 |  |
| 2026-12-14 08:02:08 | Thanamalwila (Kirindi Oya) | 1.08 | 🟢 Normal | -0.030 |  |
| 2026-12-14 08:02:39 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.51 | 🟢 Normal | -0.030 |  |
| 2026-12-14 08:03:21 | Siyambalanduwa (Heda Oya) | 1.23 | 🟢 Normal | -0.031 |  |
| 2026-12-14 08:04:42 | Thawalama (Gin Ganga) | 1.65 | 🟢 Normal | -0.035 |  |
| 2026-12-14 08:03:37 | Hanwella (Kelani Ganga) | 2.27 | 🟢 Normal | -0.051 |  |
| 2026-12-14 07:06:59 | Peradeniya (Mahaweli Ganga) | 3.50 | 🟢 Normal | -0.062 |  |
| 2026-12-14 08:02:29 | Rathnapura (Kalu Ganga) | 1.96 | 🟢 Normal | -0.069 |  |
| 2026-12-14 08:03:32 | Deraniyagala (Kelani Ganga) | 0.56 | 🟢 Normal | -0.069 |  |
| 2026-12-14 08:09:10 | Magura (Kalu Ganga) | 2.29 | 🟢 Normal | -0.099 |  |
| 2026-12-14 08:02:09 | Glencourse (Kelani Ganga) | 10.13 | 🟢 Normal | -0.116 |  |
| 2026-12-14 08:01:15 | Nagalagam Street (Kelani Ganga) | 0.52 | 🟢 Normal | -0.121 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)