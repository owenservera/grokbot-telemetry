# sandbox_telemetry_parse — 2026-12-18 02:19:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5354072 lines=11617
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5220 |
| `process_role_sample` | 5220 |
| `store_fuse_start` | 1167 |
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
| `chromeBrowserPssKb` | {'int': 5220} |
| `chromeGpuPssKb` | {'int': 5220} |
| `chromeOtherPssKb` | {'int': 5220} |
| `chromeProcesses` | {'int': 5220} |
| `chromeProfiles` | {'int': 5220} |
| `chromeRendererMaxPssKb` | {'int': 5220} |
| `chromeRendererPssKb` | {'int': 5220} |
| `chromeRenderers` | {'int': 5220} |
| `chromeTabs` | {'int': 5220} |
| `chromeTabsProbedProfiles` | {'int': 5220} |
| `chromeUtilityPssKb` | {'int': 5220} |
| `desktopPssKb` | {'int': 5220} |
| `hostPssKb` | {'int': 5220} |
| `kind` | {'str': 5220} |
| `memAvailableKb` | {'int': 5220} |
| `memTotalKb` | {'int': 5220} |
| `otherPssKb` | {'int': 5220} |
| `processes` | {'int': 5220} |
| `pssFallbackProcesses` | {'int': 5220} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5220} |
| `boundedLogPssKb` | {'int': 5220} |
| `boxNodeOtherPssKb` | {'int': 5220} |
| `cookiePersistPssKb` | {'int': 5220} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5220} |
| `execDaemonWindowProcesses` | {'int': 5220} |
| `execDaemonWindowPssKb` | {'int': 5220} |
| `kind` | {'str': 5220} |
| `playwrightServerPssKb` | {'int': 5220} |
| `playwrightWorkerPssKb` | {'int': 5220} |
| `sandHostPssKb` | {'int': 5220} |
| `sessionSyncPssKb` | {'int': 5220} |
| `supervisorPssKb` | {'int': 5220} |
| `uaGovernorPssKb` | {'int': 5220} |
| `unrecognizedNodeProcesses` | {'int': 5220} |
| `unrecognizedNodePssKb` | {'int': 5220} |
| `webBotAuthPssKb` | {'int': 5220} |
| `windowRouterPssKb` | {'int': 5220} |
| `xfcePanelPssKb` | {'int': 5220} |
| `xvfbPssKb` | {'int': 5220} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1167} |
| `kind` | {'str': 1167} |
| `source` | {'str': 1167} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5220 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
