# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--31_10:02:53-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **357,407 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **19** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 10:02:53 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:02:50 | Nakkala (Kumbukkan Oya) | 1.60 | 🟢 Normal | -0.020 |  |
| 2026-12-31 10:02:50 | Wellawaya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:02:45 | Hanwella (Kelani Ganga) | 1.08 | 🟢 Normal | -0.020 |  |
| 2026-12-31 10:02:42 | Thaldena (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:02:34 | Giriulla (Maha Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:02:20 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:02:12 | Siyambalanduwa (Heda Oya) | 1.54 | 🟢 Normal | -0.049 |  |
| 2026-12-31 10:02:03 | Kithulgala (Kelani Ganga) | 1.10 | 🟢 Normal | -0.101 |  |
| 2026-12-31 10:02:02 | Horowpothana (Yan Oya) | 2.88 | 🟢 Normal | -0.095 |  |
| 2026-12-31 10:01:56 | Ellagawa (Kalu Ganga) | 5.44 | 🟢 Normal | -0.051 |  |
| 2026-12-31 10:01:52 | Moragaswewa (Deduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:01:34 | Thanthirimale (Malwathu Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:01:33 | Moraketiya (Walawe Ganga) | 2.35 | 🟢 Normal | -0.359 |  |
| 2026-12-31 10:01:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.02 | 🟢 Normal | -0.031 |  |
| 2026-12-31 10:01:10 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-31 10:01:09 | Kuda Oya (Kirindi Oya) | 1.65 | 🟢 Normal | -0.010 |  |
| 2026-12-31 09:15:34 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:14:42 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 09:01:36 | Manampitiya (Mahaweli Ganga) | 3.06 | 🟡 Alert | -0.040 |  |
| 2026-12-31 09:02:56 | Peradeniya (Mahaweli Ganga) | 1.90 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-12-31 09:01:42 | Weraganthota (Mahaweli Ganga) | -0.76 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-31 10:01:10 | Padiyathalawa (Maduru Oya) | 1.45 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-31 09:03:52 | Thanamalwila (Kirindi Oya) | 1.64 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-31 10:02:50 | Wellawaya (Kirindi Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:01:52 | Moragaswewa (Deduru Oya) | 0.97 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:02:20 | Nawalapitiya (Mahaweli Ganga) | 1.02 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:15:34 | Yaka Wewa (Ma Oya) | 0.60 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:02:34 | Giriulla (Maha Oya) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:08:18 | Galgamuwa (Mee Oya) | 0.35 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:02:59 | Pitabeddara (Nilwala Ganga) | 1.12 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:04:56 | Norwood (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:09:53 | Baddegama (Gin Ganga) | 2.27 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:02:42 | Thaldena (Mahaweli Ganga) | 1.16 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:02:53 | Katharagama (Menik Ganga) | 0.42 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:07:04 | Holombuwa (Kelani Ganga) | 0.46 | 🟢 Normal | 0.000 |  |
| 2026-12-31 10:01:34 | Thanthirimale (Malwathu Oya) | 1.40 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:02:40 | Urawa (Nilwala Ganga) | 0.59 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:14:42 | Thalgahagoda (Nilwala Ganga) | 0.50 | 🟢 Normal | 0.000 |  |
| 2026-12-31 09:02:31 | Badalgama (Maha Oya) | 2.33 | 🟢 Normal | -0.010 |  |
| 2026-12-31 10:01:09 | Kuda Oya (Kirindi Oya) | 1.65 | 🟢 Normal | -0.010 |  |
| 2026-12-31 09:01:24 | Dunamale (Aththanagalu Oya) | 1.00 | 🟢 Normal | -0.011 |  |
| 2026-12-31 09:09:05 | Panadugama (Nilwala Ganga) | 3.29 | 🟢 Normal | -0.013 |  |
| 2026-12-31 10:02:50 | Nakkala (Kumbukkan Oya) | 1.60 | 🟢 Normal | -0.020 |  |
| 2026-12-31 10:02:45 | Hanwella (Kelani Ganga) | 1.08 | 🟢 Normal | -0.020 |  |
| 2026-12-31 10:01:12 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.02 | 🟢 Normal | -0.031 |  |
| 2026-12-31 09:05:55 | Deraniyagala (Kelani Ganga) | 0.44 | 🟢 Normal | -0.046 |  |
| 2026-12-31 10:02:12 | Siyambalanduwa (Heda Oya) | 1.54 | 🟢 Normal | -0.049 |  |
| 2026-12-31 10:01:56 | Ellagawa (Kalu Ganga) | 5.44 | 🟢 Normal | -0.051 |  |
| 2026-12-31 09:03:56 | Putupaula (Kalu Ganga) | 0.81 | 🟢 Normal | -0.053 |  |
| 2026-12-31 09:04:03 | Thawalama (Gin Ganga) | 1.75 | 🟢 Normal | -0.059 |  |
| 2026-12-31 09:05:16 | Rathnapura (Kalu Ganga) | 1.77 | 🟢 Normal | -0.071 |  |
| 2026-12-31 09:02:39 | Glencourse (Kelani Ganga) | 9.24 | 🟢 Normal | -0.072 |  |
| 2026-12-31 09:03:25 | Nagalagam Street (Kelani Ganga) | 0.40 | 🟢 Normal | -0.093 |  |
| 2026-12-31 10:02:02 | Horowpothana (Yan Oya) | 2.88 | 🟢 Normal | -0.095 |  |
| 2026-12-31 09:09:37 | Magura (Kalu Ganga) | 2.01 | 🟢 Normal | -0.101 |  |
| 2026-12-31 10:02:03 | Kithulgala (Kelani Ganga) | 1.10 | 🟢 Normal | -0.101 |  |
| 2026-12-31 10:01:33 | Moraketiya (Walawe Ganga) | 2.35 | 🟢 Normal | -0.359 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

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

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)