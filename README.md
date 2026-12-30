# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--31_01:03:03-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **357,084 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Moraketiya — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **15** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 01:03:03 | Siyambalanduwa (Heda Oya) | 1.73 | 🟢 Normal | -0.019 |  |
| 2026-12-31 01:02:53 | Hanwella (Kelani Ganga) | 1.10 | 🟢 Normal | -0.066 |  |
| 2026-12-31 01:02:34 | Manampitiya (Mahaweli Ganga) | 3.46 | 🟡 Alert | 0.042 | 🔺 Rising |
| 2026-12-31 01:02:28 | Yaka Wewa (Ma Oya) | 0.61 | 🟢 Normal | -0.011 |  |
| 2026-12-31 01:02:28 | Glencourse (Kelani Ganga) | 9.51 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-31 01:02:27 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | -0.020 |  |
| 2026-12-31 01:01:52 | Nawalapitiya (Mahaweli Ganga) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-31 01:01:33 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | -0.030 |  |
| 2026-12-31 01:01:29 | Thanamalwila (Kirindi Oya) | 1.77 | 🟢 Normal | -0.061 |  |
| 2026-12-31 01:01:24 | Thalgahagoda (Nilwala Ganga) | 0.52 | 🟢 Normal | -0.010 |  |
| 2026-12-31 01:01:14 | Giriulla (Maha Oya) | 1.19 | 🟢 Normal | -0.020 |  |
| 2026-12-31 01:01:13 | Ellagawa (Kalu Ganga) | 5.68 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-31 01:01:04 | Nakkala (Kumbukkan Oya) | 1.70 | 🟢 Normal | -0.021 |  |
| 2026-12-31 01:01:02 | Peradeniya (Mahaweli Ganga) | 2.08 | 🟢 Normal | -0.023 |  |
| 2026-12-31 00:42:38 | Dunamale (Aththanagalu Oya) | 1.14 | 🟢 Normal | 0.000 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-31 01:02:34 | Manampitiya (Mahaweli Ganga) | 3.46 | 🟡 Alert | 0.042 | 🔺 Rising |
| 2026-12-31 00:07:12 | Moraketiya (Walawe Ganga) | 3.16 | 🟡 Alert | 0.000 |  |
| 2026-12-31 00:05:58 | Baddegama (Gin Ganga) | 2.02 | 🟢 Normal | 0.191 | 🔺 Rising |
| 2026-12-30 18:04:20 | Weraganthota (Mahaweli Ganga) | 0.59 | 🟢 Normal | 0.103 | 🔺 Rising |
| 2026-12-31 00:06:58 | Kalawellawa (Millakanda) (Kalu Ganga) | 2.42 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-31 01:01:13 | Ellagawa (Kalu Ganga) | 5.68 | 🟢 Normal | 0.040 | 🔺 Rising |
| 2026-12-31 01:02:28 | Glencourse (Kelani Ganga) | 9.51 | 🟢 Normal | 0.031 | 🔺 Rising |
| 2026-12-31 00:05:46 | Pitabeddara (Nilwala Ganga) | 1.13 | 🟢 Normal | 0.030 | 🔺 Rising |
| 2026-12-31 00:07:50 | Panadugama (Nilwala Ganga) | 3.15 | 🟢 Normal | 0.022 | 🔺 Rising |
| 2026-12-31 00:06:43 | Magura (Kalu Ganga) | 2.26 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-31 00:03:55 | Kithulgala (Kelani Ganga) | 1.59 | 🟢 Normal | 0.000 |  |
| 2026-12-31 00:10:19 | Horowpothana (Yan Oya) | 3.15 | 🟢 Normal | 0.000 |  |
| 2026-12-31 00:02:33 | Nagalagam Street (Kelani Ganga) | 0.30 | 🟢 Normal | 0.000 |  |
| 2026-12-31 00:42:38 | Dunamale (Aththanagalu Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-31 00:08:04 | Holombuwa (Kelani Ganga) | 0.49 | 🟢 Normal | 0.000 |  |
| 2026-12-31 00:05:45 | Thawalama (Gin Ganga) | 2.34 | 🟢 Normal | 0.000 |  |
| 2026-12-31 00:01:16 | Urawa (Nilwala Ganga) | 0.61 | 🟢 Normal | 0.000 |  |
| 2026-12-31 00:11:06 | Wellawaya (Kirindi Oya) | 1.49 | 🟢 Normal | -0.002 |  |
| 2026-12-31 00:07:49 | Putupaula (Kalu Ganga) | 0.60 | 🟢 Normal | -0.010 |  |
| 2026-12-31 01:01:52 | Nawalapitiya (Mahaweli Ganga) | 1.09 | 🟢 Normal | -0.010 |  |
| 2026-12-31 00:00:30 | Moragaswewa (Deduru Oya) | 0.98 | 🟢 Normal | -0.010 |  |
| 2026-12-31 01:01:24 | Thalgahagoda (Nilwala Ganga) | 0.52 | 🟢 Normal | -0.010 |  |
| 2026-12-31 01:02:28 | Yaka Wewa (Ma Oya) | 0.61 | 🟢 Normal | -0.011 |  |
| 2026-12-31 00:06:00 | Padiyathalawa (Maduru Oya) | 1.44 | 🟢 Normal | -0.019 |  |
| 2026-12-31 01:03:03 | Siyambalanduwa (Heda Oya) | 1.73 | 🟢 Normal | -0.019 |  |
| 2026-12-31 01:01:14 | Giriulla (Maha Oya) | 1.19 | 🟢 Normal | -0.020 |  |
| 2026-12-31 01:02:27 | Norwood (Kelani Ganga) | 0.89 | 🟢 Normal | -0.020 |  |
| 2026-12-31 01:01:04 | Nakkala (Kumbukkan Oya) | 1.70 | 🟢 Normal | -0.021 |  |
| 2026-12-30 18:01:10 | Thanthirimale (Malwathu Oya) | 1.47 | 🟢 Normal | -0.021 |  |
| 2026-12-31 00:01:48 | Thaldena (Mahaweli Ganga) | 1.13 | 🟢 Normal | -0.022 |  |
| 2026-12-31 01:01:02 | Peradeniya (Mahaweli Ganga) | 2.08 | 🟢 Normal | -0.023 |  |
| 2026-12-31 01:01:33 | Kuda Oya (Kirindi Oya) | 1.60 | 🟢 Normal | -0.030 |  |
| 2026-12-31 00:02:14 | Badalgama (Maha Oya) | 2.49 | 🟢 Normal | -0.032 |  |
| 2026-12-31 00:02:51 | Deraniyagala (Kelani Ganga) | 0.63 | 🟢 Normal | -0.040 |  |
| 2026-12-31 00:11:35 | Katharagama (Menik Ganga) | 0.52 | 🟢 Normal | -0.053 |  |
| 2026-12-30 17:05:29 | Galgamuwa (Mee Oya) | 0.56 | 🟢 Normal | -0.060 |  |
| 2026-12-31 01:01:29 | Thanamalwila (Kirindi Oya) | 1.77 | 🟢 Normal | -0.061 |  |
| 2026-12-31 01:02:53 | Hanwella (Kelani Ganga) | 1.10 | 🟢 Normal | -0.066 |  |
| 2026-12-31 00:08:15 | Rathnapura (Kalu Ganga) | 2.51 | 🟢 Normal | -0.115 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)