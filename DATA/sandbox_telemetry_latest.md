# sandbox_telemetry_parse — 2026-12-16 17:29:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3858288 lines=8410
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3762 |
| `process_role_sample` | 3762 |
| `store_fuse_start` | 876 |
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
| `chromeBrowserPssKb` | {'int': 3762} |
| `chromeGpuPssKb` | {'int': 3762} |
| `chromeOtherPssKb` | {'int': 3762} |
| `chromeProcesses` | {'int': 3762} |
| `chromeProfiles` | {'int': 3762} |
| `chromeRendererMaxPssKb` | {'int': 3762} |
| `chromeRendererPssKb` | {'int': 3762} |
| `chromeRenderers` | {'int': 3762} |
| `chromeTabs` | {'int': 3762} |
| `chromeTabsProbedProfiles` | {'int': 3762} |
| `chromeUtilityPssKb` | {'int': 3762} |
| `desktopPssKb` | {'int': 3762} |
| `hostPssKb` | {'int': 3762} |
| `kind` | {'str': 3762} |
| `memAvailableKb` | {'int': 3762} |
| `memTotalKb` | {'int': 3762} |
| `otherPssKb` | {'int': 3762} |
| `processes` | {'int': 3762} |
| `pssFallbackProcesses` | {'int': 3762} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3762} |
| `boundedLogPssKb` | {'int': 3762} |
| `boxNodeOtherPssKb` | {'int': 3762} |
| `cookiePersistPssKb` | {'int': 3762} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3762} |
| `execDaemonWindowProcesses` | {'int': 3762} |
| `execDaemonWindowPssKb` | {'int': 3762} |
| `kind` | {'str': 3762} |
| `playwrightServerPssKb` | {'int': 3762} |
| `playwrightWorkerPssKb` | {'int': 3762} |
| `sandHostPssKb` | {'int': 3762} |
| `sessionSyncPssKb` | {'int': 3762} |
| `supervisorPssKb` | {'int': 3762} |
| `uaGovernorPssKb` | {'int': 3762} |
| `unrecognizedNodeProcesses` | {'int': 3762} |
| `unrecognizedNodePssKb` | {'int': 3762} |
| `webBotAuthPssKb` | {'int': 3762} |
| `windowRouterPssKb` | {'int': 3762} |
| `xfcePanelPssKb` | {'int': 3762} |
| `xvfbPssKb` | {'int': 3762} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 876} |
| `kind` | {'str': 876} |
| `source` | {'str': 876} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3762 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
