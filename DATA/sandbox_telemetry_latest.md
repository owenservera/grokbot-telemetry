# sandbox_telemetry_parse — 2026-12-17 13:11:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4774182 lines=10368
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4655 |
| `process_role_sample` | 4655 |
| `store_fuse_start` | 1048 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 4655} |
| `chromeGpuPssKb` | {'int': 4655} |
| `chromeOtherPssKb` | {'int': 4655} |
| `chromeProcesses` | {'int': 4655} |
| `chromeProfiles` | {'int': 4655} |
| `chromeRendererMaxPssKb` | {'int': 4655} |
| `chromeRendererPssKb` | {'int': 4655} |
| `chromeRenderers` | {'int': 4655} |
| `chromeTabs` | {'int': 4655} |
| `chromeTabsProbedProfiles` | {'int': 4655} |
| `chromeUtilityPssKb` | {'int': 4655} |
| `desktopPssKb` | {'int': 4655} |
| `hostPssKb` | {'int': 4655} |
| `kind` | {'str': 4655} |
| `memAvailableKb` | {'int': 4655} |
| `memTotalKb` | {'int': 4655} |
| `otherPssKb` | {'int': 4655} |
| `processes` | {'int': 4655} |
| `pssFallbackProcesses` | {'int': 4655} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4655} |
| `boundedLogPssKb` | {'int': 4655} |
| `boxNodeOtherPssKb` | {'int': 4655} |
| `cookiePersistPssKb` | {'int': 4655} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4655} |
| `execDaemonWindowProcesses` | {'int': 4655} |
| `execDaemonWindowPssKb` | {'int': 4655} |
| `kind` | {'str': 4655} |
| `playwrightServerPssKb` | {'int': 4655} |
| `playwrightWorkerPssKb` | {'int': 4655} |
| `sandHostPssKb` | {'int': 4655} |
| `sessionSyncPssKb` | {'int': 4655} |
| `supervisorPssKb` | {'int': 4655} |
| `uaGovernorPssKb` | {'int': 4655} |
| `unrecognizedNodeProcesses` | {'int': 4655} |
| `unrecognizedNodePssKb` | {'int': 4655} |
| `webBotAuthPssKb` | {'int': 4655} |
| `windowRouterPssKb` | {'int': 4655} |
| `xfcePanelPssKb` | {'int': 4655} |
| `xvfbPssKb` | {'int': 4655} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1048} |
| `kind` | {'str': 1048} |
| `source` | {'str': 1048} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4655 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
