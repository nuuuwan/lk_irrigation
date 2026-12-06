# lk_irrigation 🇱🇰

![Status: Live](https://img.shields.io/badge/status-live-brightgreen)
![LastUpdated](https://img.shields.io/badge/last_updated-2026--12--06_06:14:08-green)

Realtime Data about *River Water Levels* in Sri Lanka, from the [Irrigation Deptartment](https://www.irrigation.gov.lk)'s [Hydrology and Disaster Management](https://www.irrigation.gov.lk/web/index.php?option=com_content&view=article&id=27&Itemid=128&lang=en) Division.

- [Complete Dataset](data/rwlds) with **334,875 measurements** from **39** stations.
- [Scrape and load logic](src/lk_irrigation/rwld/RiverWaterLevelDataLoadMixin.py)
- [Original Data source](https://www.arcgis.com/apps/dashboards/2cffe83c9ff5497d97375498bdf3ff38)

🇱🇰 River water alerts: 🟡 Manampitiya — Alert; 🟡 Thalgahagoda — Alert
Source: Sri Lanka Irrigation Department https://www.irrigation.gov.lk
Repo: https://github.com/nuuuwan/lk_irrigation
## River Water Level Map

![River Water Level Map](images/map.png)

## Latest measurements

*There were **39** measurements in the last **1 hour**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 06:14:08 | Wellawaya (Kirindi Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-06 06:11:56 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-06 06:11:38 | Holombuwa (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-06 06:07:41 | Padiyathalawa (Maduru Oya) | 2.60 | 🟢 Normal | -0.095 |  |
| 2026-12-06 06:07:18 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.060 |  |
| 2026-12-06 06:07:07 | Wellawaya (Kirindi Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-06 06:06:42 | Kithulgala (Kelani Ganga) | 1.91 | 🟢 Normal | 0.268 | 🔺 Rising |
| 2026-12-06 06:06:38 | Panadugama (Nilwala Ganga) | 4.89 | 🟢 Normal | -0.058 |  |
| 2026-12-06 06:05:26 | Baddegama (Gin Ganga) | 2.44 | 🟢 Normal | -0.020 |  |
| 2026-12-06 06:05:06 | Ellagawa (Kalu Ganga) | 5.06 | 🟢 Normal | -0.022 |  |
| 2026-12-06 06:05:00 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.07 | 🟢 Normal | -1.168 |  |
| 2026-12-06 06:04:49 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | -0.065 |  |
| 2026-12-06 06:04:36 | Peradeniya (Mahaweli Ganga) | 2.70 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-06 06:04:31 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-06 06:04:31 | Rathnapura (Kalu Ganga) | 1.70 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-06 06:03:40 | Glencourse (Kelani Ganga) | 9.87 | 🟢 Normal | -0.020 |  |
| 2026-12-06 06:03:31 | Putupaula (Kalu Ganga) | 1.09 | 🟢 Normal | -0.020 |  |
| 2026-12-06 06:03:28 | Manampitiya (Mahaweli Ganga) | 4.00 | 🟡 Alert | 0.122 | 🔺 Rising |
| 2026-12-06 06:03:23 | Pitabeddara (Nilwala Ganga) | 1.78 | 🟢 Normal | -72.000 |  |
| 2026-12-06 06:03:22 | Pitabeddara (Nilwala Ganga) | 1.80 | 🟢 Normal | -72.000 |  |
| 2026-12-06 06:02:55 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | -0.021 |  |
| 2026-12-06 06:02:51 | Thanamalwila (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-06 06:02:48 | Moragaswewa (Deduru Oya) | 4.32 | 🟢 Normal | 0.120 | 🔺 Rising |
| 2026-12-06 06:02:35 | Dunamale (Aththanagalu Oya) | 1.94 | 🟢 Normal | -0.011 |  |
| 2026-12-06 06:02:33 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-06 06:02:25 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 06:02:25 | Badalgama (Maha Oya) | 3.01 | 🟢 Normal | 0.000 |  |
| 2026-12-06 06:02:24 | Giriulla (Maha Oya) | 1.82 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 06:02:11 | Magura (Kalu Ganga) | 2.19 | 🟢 Normal | -0.018 |  |
| 2026-12-06 06:02:10 | Weraganthota (Mahaweli Ganga) | 1.37 | 🟢 Normal | 0.152 | 🔺 Rising |
| 2026-12-06 06:02:06 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | -0.040 |  |
| 2026-12-06 06:02:02 | Siyambalanduwa (Heda Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-06 06:01:47 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | 0.000 |  |
| 2026-12-06 06:01:46 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-12-06 06:01:38 | Hanwella (Kelani Ganga) | 1.76 | 🟢 Normal | -0.023 |  |
| 2026-12-06 06:01:33 | Thawalama (Gin Ganga) | 1.96 | 🟢 Normal | -0.076 |  |
| 2026-12-06 06:01:16 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | -0.005 |  |
| 2026-12-06 06:00:59 | Urawa (Nilwala Ganga) | 0.98 | 🟢 Normal | -0.022 |  |
| 2026-12-06 05:56:16 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.24 | 🟢 Normal | -1.168 |  |

## Latest by Station

*⌛ = Latest measurement is older than **24 hours**.*

| Measured At | Station (River Basin) | Level (m) | Alert Level | Rate-of-Rise (m/hr) | Rising Alert |
| --- | --- | ---: | --- | ---: | --- |
| 2026-12-06 06:03:28 | Manampitiya (Mahaweli Ganga) | 4.00 | 🟡 Alert | 0.122 | 🔺 Rising |
| 2026-12-06 06:01:47 | Thalgahagoda (Nilwala Ganga) | 1.50 | 🟡 Alert | 0.000 |  |
| 2026-12-06 06:06:42 | Kithulgala (Kelani Ganga) | 1.91 | 🟢 Normal | 0.268 | 🔺 Rising |
| 2026-12-06 06:02:10 | Weraganthota (Mahaweli Ganga) | 1.37 | 🟢 Normal | 0.152 | 🔺 Rising |
| 2026-12-06 06:02:48 | Moragaswewa (Deduru Oya) | 4.32 | 🟢 Normal | 0.120 | 🔺 Rising |
| 2026-12-06 05:33:13 | Horowpothana (Yan Oya) | 4.31 | 🟢 Normal | 0.118 | 🔺 Rising |
| 2026-12-06 06:02:33 | Deraniyagala (Kelani Ganga) | 0.53 | 🟢 Normal | 0.071 | 🔺 Rising |
| 2026-12-06 06:04:31 | Rathnapura (Kalu Ganga) | 1.70 | 🟢 Normal | 0.068 | 🔺 Rising |
| 2026-12-06 06:04:31 | Nawalapitiya (Mahaweli Ganga) | 1.23 | 🟢 Normal | 0.021 | 🔺 Rising |
| 2026-12-06 06:02:24 | Giriulla (Maha Oya) | 1.82 | 🟢 Normal | 0.020 | 🔺 Rising |
| 2026-12-06 06:04:36 | Peradeniya (Mahaweli Ganga) | 2.70 | 🟢 Normal | 0.019 | 🔺 Rising |
| 2026-12-06 06:02:25 | Katharagama (Menik Ganga) | -0.04 | 🟢 Normal | 0.010 | 🔺 Rising |
| 2026-12-06 06:14:08 | Wellawaya (Kirindi Oya) | 1.14 | 🟢 Normal | 0.000 |  |
| 2026-12-06 06:11:56 | Yaka Wewa (Ma Oya) | 0.78 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:09:42 | Galgamuwa (Mee Oya) | 0.51 | 🟢 Normal | 0.000 |  |
| 2026-12-06 06:02:02 | Siyambalanduwa (Heda Oya) | 1.00 | 🟢 Normal | 0.000 |  |
| 2026-12-06 06:02:25 | Badalgama (Maha Oya) | 3.01 | 🟢 Normal | 0.000 |  |
| 2026-12-06 06:11:38 | Holombuwa (Kelani Ganga) | 0.81 | 🟢 Normal | 0.000 |  |
| 2026-12-05 18:05:19 | Thanthirimale (Malwathu Oya) | 1.73 | 🟢 Normal | 0.000 |  |
| 2026-12-06 06:02:51 | Thanamalwila (Kirindi Oya) | 1.13 | 🟢 Normal | 0.000 |  |
| 2026-12-06 06:01:16 | Kuda Oya (Kirindi Oya) | 1.55 | 🟢 Normal | -0.005 |  |
| 2026-12-06 06:01:46 | Moraketiya (Walawe Ganga) | 1.74 | 🟢 Normal | -0.010 |  |
| 2026-12-06 06:02:35 | Dunamale (Aththanagalu Oya) | 1.94 | 🟢 Normal | -0.011 |  |
| 2026-12-06 06:02:11 | Magura (Kalu Ganga) | 2.19 | 🟢 Normal | -0.018 |  |
| 2026-12-06 06:03:40 | Glencourse (Kelani Ganga) | 9.87 | 🟢 Normal | -0.020 |  |
| 2026-12-06 06:05:26 | Baddegama (Gin Ganga) | 2.44 | 🟢 Normal | -0.020 |  |
| 2026-12-06 06:03:31 | Putupaula (Kalu Ganga) | 1.09 | 🟢 Normal | -0.020 |  |
| 2026-12-06 06:02:55 | Norwood (Kelani Ganga) | 0.85 | 🟢 Normal | -0.021 |  |
| 2026-12-06 06:05:06 | Ellagawa (Kalu Ganga) | 5.06 | 🟢 Normal | -0.022 |  |
| 2026-12-06 06:00:59 | Urawa (Nilwala Ganga) | 0.98 | 🟢 Normal | -0.022 |  |
| 2026-12-06 06:01:38 | Hanwella (Kelani Ganga) | 1.76 | 🟢 Normal | -0.023 |  |
| 2026-12-06 06:02:06 | Nakkala (Kumbukkan Oya) | 1.62 | 🟢 Normal | -0.040 |  |
| 2026-12-06 06:06:38 | Panadugama (Nilwala Ganga) | 4.89 | 🟢 Normal | -0.058 |  |
| 2026-12-06 06:07:18 | Nagalagam Street (Kelani Ganga) | 0.49 | 🟢 Normal | -0.060 |  |
| 2026-12-06 06:04:49 | Thaldena (Mahaweli Ganga) | 0.98 | 🟢 Normal | -0.065 |  |
| 2026-12-06 06:01:33 | Thawalama (Gin Ganga) | 1.96 | 🟢 Normal | -0.076 |  |
| 2026-12-06 06:07:41 | Padiyathalawa (Maduru Oya) | 2.60 | 🟢 Normal | -0.095 |  |
| 2026-12-06 06:05:00 | Kalawellawa (Millakanda) (Kalu Ganga) | 4.07 | 🟢 Normal | -1.168 |  |
| 2026-12-06 06:03:23 | Pitabeddara (Nilwala Ganga) | 1.78 | 🟢 Normal | -72.000 |  |

## River Water Level Charts by Station

### Manampitiya (Mahaweli Ganga)

![Manampitiya](images/stations/manampitiya.png)

### Thalgahagoda (Nilwala Ganga)

![Thalgahagoda](images/stations/thalgahagoda.png)

### Kithulgala (Kelani Ganga)

![Kithulgala](images/stations/kithulgala.png)

### Weraganthota (Mahaweli Ganga)

![Weraganthota](images/stations/weraganthota.png)

### Moragaswewa (Deduru Oya)

![Moragaswewa](images/stations/moragaswewa.png)

### Horowpothana (Yan Oya)

![Horowpothana](images/stations/horowpothana.png)

### Deraniyagala (Kelani Ganga)

![Deraniyagala](images/stations/deraniyagala.png)

### Rathnapura (Kalu Ganga)

![Rathnapura](images/stations/rathnapura.png)

### Nawalapitiya (Mahaweli Ganga)

![Nawalapitiya](images/stations/nawalapitiya.png)

### Giriulla (Maha Oya)

![Giriulla](images/stations/giriulla.png)

### Peradeniya (Mahaweli Ganga)

![Peradeniya](images/stations/peradeniya.png)

### Katharagama (Menik Ganga)

![Katharagama](images/stations/katharagama.png)

### Wellawaya (Kirindi Oya)

![Wellawaya](images/stations/wellawaya.png)

### Yaka Wewa (Ma Oya)

![Yaka Wewa](images/stations/yaka-wewa.png)

### Galgamuwa (Mee Oya)

![Galgamuwa](images/stations/galgamuwa.png)

### Siyambalanduwa (Heda Oya)

![Siyambalanduwa](images/stations/siyambalanduwa.png)

### Badalgama (Maha Oya)

![Badalgama](images/stations/badalgama.png)

### Holombuwa (Kelani Ganga)

![Holombuwa](images/stations/holombuwa.png)

### Thanthirimale (Malwathu Oya)

![Thanthirimale](images/stations/thanthirimale.png)

### Thanamalwila (Kirindi Oya)

![Thanamalwila](images/stations/thanamalwila.png)

### Kuda Oya (Kirindi Oya)

![Kuda Oya](images/stations/kuda-oya.png)

### Moraketiya (Walawe Ganga)

![Moraketiya](images/stations/moraketiya.png)

### Dunamale (Aththanagalu Oya)

![Dunamale](images/stations/dunamale.png)

### Magura (Kalu Ganga)

![Magura](images/stations/magura.png)

### Glencourse (Kelani Ganga)

![Glencourse](images/stations/glencourse.png)

### Baddegama (Gin Ganga)

![Baddegama](images/stations/baddegama.png)

### Putupaula (Kalu Ganga)

![Putupaula](images/stations/putupaula.png)

### Norwood (Kelani Ganga)

![Norwood](images/stations/norwood.png)

### Ellagawa (Kalu Ganga)

![Ellagawa](images/stations/ellagawa.png)

### Urawa (Nilwala Ganga)

![Urawa](images/stations/urawa.png)

### Hanwella (Kelani Ganga)

![Hanwella](images/stations/hanwella.png)

### Nakkala (Kumbukkan Oya)

![Nakkala](images/stations/nakkala.png)

### Panadugama (Nilwala Ganga)

![Panadugama](images/stations/panadugama.png)

### Nagalagam Street (Kelani Ganga)

![Nagalagam Street](images/stations/nagalagam-street.png)

### Thaldena (Mahaweli Ganga)

![Thaldena](images/stations/thaldena.png)

### Thawalama (Gin Ganga)

![Thawalama](images/stations/thawalama.png)

### Padiyathalawa (Maduru Oya)

![Padiyathalawa](images/stations/padiyathalawa.png)

### Kalawellawa (Millakanda) (Kalu Ganga)

![Kalawellawa (Millakanda)](images/stations/kalawellawa-(millakanda).png)

### Pitabeddara (Nilwala Ganga)

![Pitabeddara](images/stations/pitabeddara.png)

![Maintainer](https://img.shields.io/badge/maintainer-nuuuwan-red)
![MadeWith](https://img.shields.io/badge/made_with-python-blue)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)