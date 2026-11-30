# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--11--30_10:06:26-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **329,662 measurements** from **39** stations.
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
| 2026-11-30 10:06:26 | Magura (Kalu Ganga) | 2.21 | 🟢 Normal | -0.049 |  |
| 2026-11-30 10:06:06 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 10:06:03 | Thanamalwila (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-11-30 10:06:00 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-11-30 10:06:00 | Thawalama (Gin Ganga) | 2.02 | 🟢 Normal | -0.019 |  |
| 2026-11-30 10:05:32 | Peradeniya (Mahaweli Ganga) | 2.48 | 🟢 Normal | -0.029 |  |
| 2026-11-30 10:05:28 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-11-30 10:04:58 | Urawa (Nilwala Ganga) | 1.17 | 🟢 Normal | -0.021 |  |
| 2026-11-30 10:04:42 | Moraketiya (Walawe Ganga) | 1.67 | 🟢 Normal | -0.075 |  |
| 2026-11-30 10:04:36 | Thaldena (Mahaweli Ganga) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-11-30 10:04:22 | Badalgama (Maha Oya) | 2.84 | 🟢 Normal | -0.010 |  |
| 2026-11-30 10:04:21 | Putupaula (Kalu Ganga) | 1.15 | 🟢 Normal | -0.029 |  |
| 2026-11-30 10:04:13 | Dunamale (Aththanagalu Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-11-30 10:04:11 | Yaka Wewa (Ma Oya) | 0.49 | 🟢 Normal | -0.010 |  |
| 2026-11-30 10:03:52 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-11-30 10:03:44 | Wellawaya (Kirindi Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-11-30 10:03:43 | Deraniyagala (Kelani Ganga) | 0.68 | 🟢 Normal | -0.020 |  |
| 2026-11-30 10:03:28 | Panadugama (Nilwala Ganga) | 5.84 | 🟡 Alert | -0.048 |  |
| 2026-11-30 10:03:21 | Hanwella (Kelani Ganga) | 2.00 | 🟢 Normal | -0.030 |  |
| 2026-11-30 10:02:59 | Ellagawa (Kalu Ganga) | 6.30 | 🟢 Normal | -0.010 |  |
| 2026-11-30 10:02:52 | Rathnapura (Kalu Ganga) | 2.50 | 🟢 Normal | -0.112 |  |
| 2026-11-30 10:02:43 | Giriulla (Maha Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-11-30 10:02:30 | Horowpothana (Yan Oya) | 2.11 | 🟢 Normal | -0.010 |  |
| 2026-11-30 10:02:02 | Kithulgala (Kelani Ganga) | 1.33 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-11-30 10:01:49 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.091 |  |
| 2026-11-30 10:01:26 | Pitabeddara (Nilwala Ganga) | 1.84 | 🟢 Normal | -0.062 |  |
| 2026-11-30 10:01:22 | Thanthirimale (Malwathu Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-11-30 10:01:22 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-11-30 10:01:10 | Padiyathalawa (Maduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-11-30 10:00:24 | Nakkala (Kumbukkan Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 09:59:28 | Siyambalanduwa (Heda Oya) | 0.61 | 🟢 Normal | -0.010 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-11-30 10:03:52 | Thalgahagoda (Nilwala Ganga) | 1.45 | 🟡 Alert | 0.000 |  |
| 2026-11-30 10:03:28 | Panadugama (Nilwala Ganga) | 5.84 | 🟡 Alert | -0.048 |  |
| 2026-11-30 10:02:02 | Kithulgala (Kelani Ganga) | 1.33 | 🟢 Normal | 0.041 | 🔺 Rising |
| 2026-11-30 10:06:00 | Weraganthota (Mahaweli Ganga) | -2.02 | 🟢 Normal | 0.000 |  |
| 2026-11-30 10:00:24 | Nakkala (Kumbukkan Oya) | 0.85 | 🟢 Normal | 0.000 |  |
| 2026-11-30 10:05:28 | Moragaswewa (Deduru Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-11-30 10:02:43 | Giriulla (Maha Oya) | 1.57 | 🟢 Normal | 0.000 |  |
| 2026-11-30 09:02:23 | Galgamuwa (Mee Oya) | 0.19 | 🟢 Normal | 0.000 |  |
| 2026-11-30 09:09:31 | Norwood (Kelani Ganga) | 0.84 | 🟢 Normal | 0.000 |  |
| 2026-11-30 10:01:10 | Padiyathalawa (Maduru Oya) | 0.45 | 🟢 Normal | 0.000 |  |
| 2026-11-30 10:04:13 | Dunamale (Aththanagalu Oya) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-11-30 10:04:36 | Thaldena (Mahaweli Ganga) | 0.48 | 🟢 Normal | 0.000 |  |
| 2026-11-30 10:06:06 | Katharagama (Menik Ganga) | 0.56 | 🟢 Normal | 0.000 |  |
| 2026-11-30 10:06:03 | Thanamalwila (Kirindi Oya) | 1.49 | 🟢 Normal | 0.000 |  |
| 2026-11-30 10:04:22 | Badalgama (Maha Oya) | 2.84 | 🟢 Normal | -0.010 |  |
| 2026-11-30 10:03:44 | Wellawaya (Kirindi Oya) | 1.34 | 🟢 Normal | -0.010 |  |
| 2026-11-30 10:02:59 | Ellagawa (Kalu Ganga) | 6.30 | 🟢 Normal | -0.010 |  |
| 2026-11-30 10:01:22 | Nawalapitiya (Mahaweli Ganga) | 1.19 | 🟢 Normal | -0.010 |  |
| 2026-11-30 09:09:34 | Baddegama (Gin Ganga) | 2.19 | 🟢 Normal | -0.010 |  |
| 2026-11-30 10:04:11 | Yaka Wewa (Ma Oya) | 0.49 | 🟢 Normal | -0.010 |  |
| 2026-11-30 10:01:22 | Thanthirimale (Malwathu Oya) | 1.26 | 🟢 Normal | -0.010 |  |
| 2026-11-30 09:59:28 | Siyambalanduwa (Heda Oya) | 0.61 | 🟢 Normal | -0.010 |  |
| 2026-11-30 10:02:30 | Horowpothana (Yan Oya) | 2.11 | 🟢 Normal | -0.010 |  |
| 2026-11-30 10:06:00 | Thawalama (Gin Ganga) | 2.02 | 🟢 Normal | -0.019 |  |
| 2026-11-30 10:03:43 | Deraniyagala (Kelani Ganga) | 0.68 | 🟢 Normal | -0.020 |  |
| 2026-11-30 09:02:27 | Kuda Oya (Kirindi Oya) | 1.75 | 🟢 Normal | -0.020 |  |
| 2026-11-30 10:04:58 | Urawa (Nilwala Ganga) | 1.17 | 🟢 Normal | -0.021 |  |
| 2026-11-30 09:07:48 | Holombuwa (Kelani Ganga) | 0.83 | 🟢 Normal | -0.021 |  |
| 2026-11-30 10:05:32 | Peradeniya (Mahaweli Ganga) | 2.48 | 🟢 Normal | -0.029 |  |
| 2026-11-30 10:04:21 | Putupaula (Kalu Ganga) | 1.15 | 🟢 Normal | -0.029 |  |
| 2026-11-30 10:03:21 | Hanwella (Kelani Ganga) | 2.00 | 🟢 Normal | -0.030 |  |
| 2026-11-30 09:03:19 | Manampitiya (Mahaweli Ganga) | 0.86 | 🟢 Normal | -0.039 |  |
| 2026-11-30 09:04:49 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.96 | 🟢 Normal | -0.043 |  |
| 2026-11-30 10:06:26 | Magura (Kalu Ganga) | 2.21 | 🟢 Normal | -0.049 |  |
| 2026-11-30 09:06:17 | Glencourse (Kelani Ganga) | 10.15 | 🟢 Normal | -0.057 |  |
| 2026-11-30 10:01:26 | Pitabeddara (Nilwala Ganga) | 1.84 | 🟢 Normal | -0.062 |  |
| 2026-11-30 10:04:42 | Moraketiya (Walawe Ganga) | 1.67 | 🟢 Normal | -0.075 |  |
| 2026-11-30 10:01:49 | Nagalagam Street (Kelani Ganga) | 0.34 | 🟢 Normal | -0.091 |  |
| 2026-11-30 10:02:52 | Rathnapura (Kalu Ganga) | 2.50 | 🟢 Normal | -0.112 |  |

## River Water Level Charts by Station

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)