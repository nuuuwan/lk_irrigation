# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--27_08:03:11-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **353,762 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **21** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 08:03:11 | Badalgama (Maha Oya) | 2.36 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:03:11 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-27 08:03:06 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | -0.021 |  |
| 2026-12-27 08:02:46 | Urawa (Nilwala Ganga) | 0.76 | 🟢 Normal | -0.012 |  |
| 2026-12-27 08:02:46 | Thaldena (Mahaweli Ganga) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:02:41 | Weraganthota (Mahaweli Ganga) | -0.88 | 🟢 Normal | -0.144 |  |
| 2026-12-27 08:02:26 | Wellawaya (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:02:15 | Thalgahagoda (Nilwala Ganga) | 0.75 | 🟢 Normal | -0.011 |  |
| 2026-12-27 08:02:15 | Manampitiya (Mahaweli Ganga) | 3.09 | 🟡 Alert | 0.000 |  |
| 2026-12-27 08:01:48 | Siyambalanduwa (Heda Oya) | 1.41 | 🟢 Normal | -0.041 |  |
| 2026-12-27 08:01:41 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.096 |  |
| 2026-12-27 08:01:33 | Baddegama (Gin Ganga) | 1.78 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:01:32 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:01:27 | Thanthirimale (Malwathu Oya) | 1.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 08:01:18 | Ellagawa (Kalu Ganga) | 5.13 | 🟢 Normal | -0.020 |  |
| 2026-12-27 08:01:11 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:01:08 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | -0.012 |  |
| 2026-12-27 08:01:03 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:00:33 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-27 07:36:33 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-27 07:27:07 | Panadugama (Nilwala Ganga) | 3.70 | 🟢 Normal | -0.045 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-27 08:02:15 | Manampitiya (Mahaweli Ganga) | 3.09 | 🟡 Alert | 0.000 |  |
| 2026-12-27 07:15:28 | Dunamale (Aththanagalu Oya) | 1.40 | 🟢 Normal | 0.082 | 🔺 Rising |
| 2026-12-27 08:03:11 | Hanwella (Kelani Ganga) | 0.84 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-27 07:03:26 | Deraniyagala (Kelani Ganga) | 0.49 | 🟢 Normal | 0.039 | 🔺 Rising |
| 2026-12-27 07:17:31 | Magura (Kalu Ganga) | 1.93 | 🟢 Normal | 0.023 | 🔺 Rising |
| 2026-12-27 07:03:23 | Kithulgala (Kelani Ganga) | 1.56 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-27 07:00:42 | Nawalapitiya (Mahaweli Ganga) | 1.03 | 🟢 Normal | 0.011 | 🔺 Rising |
| 2026-12-27 08:01:27 | Thanthirimale (Malwathu Oya) | 1.26 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-27 08:02:26 | Wellawaya (Kirindi Oya) | 1.33 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:01:32 | Yaka Wewa (Ma Oya) | 0.55 | 🟢 Normal | 0.000 |  |
| 2026-12-27 07:10:19 | Giriulla (Maha Oya) | 1.20 | 🟢 Normal | 0.000 |  |
| 2026-12-27 07:01:20 | Galgamuwa (Mee Oya) | 0.25 | 🟢 Normal | 0.000 |  |
| 2026-12-27 07:36:33 | Pitabeddara (Nilwala Ganga) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-27 07:08:48 | Norwood (Kelani Ganga) | 0.68 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:01:11 | Padiyathalawa (Maduru Oya) | 1.35 | 🟢 Normal | 0.000 |  |
| 2026-12-27 08:00:33 | Moraketiya (Walawe Ganga) | 1.72 | 🟢 Normal | 0.000 |  |
| 2026-12-27 07:10:39 | Kuda Oya (Kirindi Oya) | 1.43 | 🟢 Normal | 0.000 |  |
| 2026-12-27 07:03:30 | Thanamalwila (Kirindi Oya) | 1.34 | 🟢 Normal | 0.000 |  |
| 2026-12-27 07:17:41 | Horowpothana (Yan Oya) | 2.16 | 🟢 Normal | -0.008 |  |
| 2026-12-27 07:09:05 | Katharagama (Menik Ganga) | 0.24 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:02:46 | Thaldena (Mahaweli Ganga) | 0.89 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:01:33 | Baddegama (Gin Ganga) | 1.78 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:01:03 | Nakkala (Kumbukkan Oya) | 1.46 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:03:11 | Badalgama (Maha Oya) | 2.36 | 🟢 Normal | -0.010 |  |
| 2026-12-27 08:02:15 | Thalgahagoda (Nilwala Ganga) | 0.75 | 🟢 Normal | -0.011 |  |
| 2026-12-27 08:01:08 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | -0.012 |  |
| 2026-12-27 08:02:46 | Urawa (Nilwala Ganga) | 0.76 | 🟢 Normal | -0.012 |  |
| 2026-12-27 08:01:18 | Ellagawa (Kalu Ganga) | 5.13 | 🟢 Normal | -0.020 |  |
| 2026-12-27 07:02:01 | Moragaswewa (Deduru Oya) | 1.14 | 🟢 Normal | -0.021 |  |
| 2026-12-27 08:03:06 | Putupaula (Kalu Ganga) | 0.78 | 🟢 Normal | -0.021 |  |
| 2026-12-27 07:04:32 | Glencourse (Kelani Ganga) | 9.23 | 🟢 Normal | -0.039 |  |
| 2026-12-27 08:01:48 | Siyambalanduwa (Heda Oya) | 1.41 | 🟢 Normal | -0.041 |  |
| 2026-12-27 07:10:20 | Thawalama (Gin Ganga) | 1.79 | 🟢 Normal | -0.045 |  |
| 2026-12-27 07:27:07 | Panadugama (Nilwala Ganga) | 3.70 | 🟢 Normal | -0.045 |  |
| 2026-12-27 07:02:35 | Rathnapura (Kalu Ganga) | 1.88 | 🟢 Normal | -0.049 |  |
| 2026-12-27 08:01:41 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | -0.096 |  |
| 2026-12-27 08:02:41 | Weraganthota (Mahaweli Ganga) | -0.88 | 🟢 Normal | -0.144 |  |
| 2026-12-27 07:07:19 | Kalawellawa (Millakanda) (Kalu Ganga) | 3.50 | 🟢 Normal | -0.294 |  |
| 2026-12-27 07:05:06 | Peradeniya (Mahaweli Ganga) | 1.95 | 🟢 Normal | -36.000 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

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

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)